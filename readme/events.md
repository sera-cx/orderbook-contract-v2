# Reading Sera Settlement Events

The integration architecture ends at "Settle & Emit Events". This document picks up
there, for anyone building an indexer, a reconciliation job, an accounting export or
a public rate feed on top of Sera.

Everything below is read from `src/Sera.sol` and `src/SeraLib.sol` on this branch.
No API key, no account and no permission is required to consume any of it: the
settlement record is on chain and public.

## `OrderMatched`

```solidity
event OrderMatched(
    bytes32 indexed orderHash0,
    address indexed user0,
    address token0,
    uint256 amount0,
    uint256 protocolTake0,
    bytes32 indexed orderHash1,
    address user1,
    address token1,
    uint256 amount1,
    uint256 protocolTake1
);
```

Canonical signature and topic:

```
OrderMatched(bytes32,address,address,uint256,uint256,bytes32,address,address,uint256,uint256)
0x00b9b17a8613f215fa4b812bdab22f8399486a104e6a93ed04090c31a42b54a5
```

Derive the topic with `keccak256` over the signature string rather than pasting the
constant, so a future change to the event shape surfaces as a failing test instead
of a silently empty log query.

### Log layout

Three parameters are indexed, and they are not the three you might expect.

| topic | value |
|---|---|
| `topics[0]` | event signature hash |
| `topics[1]` | `orderHash0` |
| `topics[2]` | `user0` |
| `topics[3]` | `orderHash1` |

`user1` is **not** indexed. It sits in the data section. A filter on
`topics[2]` therefore finds the trades where an address held the order in slot 0,
not every trade the address took part in. To follow one account completely, query
without the address topic and read `user1` out of the data as well.

The data section is seven 32 byte words, in declaration order:

| word | field | type |
|---|---|---|
| 0 | `token0` | address |
| 1 | `amount0` | uint256 |
| 2 | `protocolTake0` | uint256 |
| 3 | `user1` | address |
| 4 | `token1` | address |
| 5 | `amount1` | uint256 |
| 6 | `protocolTake1` | uint256 |

### What the amounts mean

Both emit sites pass the **from** side of each order:

- `token0` is `_match.order0.fromToken` and `amount0` is what `user0` sent
- `token1` is `_match.order1.fromToken` and `amount1` is what `user1` sent

So a single log carries both legs of the swap, and the rate implied by the match is
`amount1 / amount0`, adjusted for each token's decimals.

`OrderMatched` is emitted from two places and the field order is identical in both:

- `_executeMatch`, reached from `matchOrders`, where `amount0` is the signed
  `matchAmount0`
- the routed settlement path, where `amount0` is `effectiveMatchAmount0`, which is
  the amount the leg actually settled and may differ from the signed figure

Read the amounts off the log rather than off the order you signed. The log is the
record of what settled.

### What `protocolTake` is, and what it is not

`protocolTake` is not a fee percentage. It is a sum of two different things:

```solidity
calc.protocolFee0 = Math.mulDiv(executionValue1, _match.order1.feeBps, BPS_DENOMINATOR);
calc.protocolTake0 = calc.protocolFee0 + protocolSpread0;
```

Two properties follow, both easy to get wrong from the outside:

1. **The fee on one side is set by the other side's order.** `protocolFee0` uses
   `order1.feeBps`. `feeBps` is a per-order field, not a global constant, so there
   is no single protocol rate to hard code.
2. **`executionValue` is not in the log.** Because the take is fee plus the
   protocol's configured share of the spread, and only their sum is emitted, the
   split cannot be recovered from the event alone. An indexer can report
   `protocolTake` exactly. It should not present it as a fee rate.

`BPS_DENOMINATOR` is `100_000_000_000_000` in `SeraLib.sol`, so `feeBps` is
expressed in hundred-trillionths, and `feeBps > BPS_DENOMINATOR` reverts with
`InvalidFee`.

### Deriving a settled rate

For a log with token decimals `d0` and `d1`:

```
rate = (amount1 / 10**d1) / (amount0 / 10**d0)
```

This is the **matched** rate: the price at which the two orders crossed. It is not
what either party netted, because the take is applied per side and the payout also
carries each side's share of the spread. Reporting the matched rate as a settled
rate is correct. Reporting it as either party's net is not.

## `OrderFullyFilled`

```solidity
event OrderFullyFilled(bytes32 indexed orderHash, address indexed user);
```

```
OrderFullyFilled(bytes32,address)
0x56794d60496d1481d6f92ca5448796adf2dcdfac5b55592c1eea8fefc1706f74
```

Emitted in the same transaction as the `OrderMatched` that completes a side. Since
orders can be worked in pieces, this is the signal that an order hash is finished
and will not appear again.

One asymmetry worth knowing when tracking fills. On the signature checked
`matchOrders` path, order0's fill is persisted to `filledAmount[orderHash0]`. On the
SOR taker path it is deliberately not persisted, because that leg is bounded by the
signed intent envelope and `consumeIntentUuid` rather than by a shared fill counter.
`OrderFullyFilled` is still emitted for it, computed from the leg itself. An indexer
that reconciles emitted fills against on-chain `filledAmount` should expect the
routed taker legs to be absent from that mapping by design.

## A minimal consumer

```js
const ORDER_MATCHED = keccak256(
  'OrderMatched(bytes32,address,address,uint256,uint256,bytes32,address,address,uint256,uint256)'
);

// eth_getLogs
{
  address: SERA_ADDRESS,
  topics: [ORDER_MATCHED],
  fromBlock, toBlock
}

// per log
const orderHash0 = log.topics[1];
const user0      = '0x' + log.topics[2].slice(26);
const orderHash1 = log.topics[3];

const w = i => log.data.slice(2 + i * 64, 66 + i * 64);
const token0        = '0x' + w(0).slice(24);
const amount0       = BigInt('0x' + w(1));
const protocolTake0 = BigInt('0x' + w(2));
const user1         = '0x' + w(3).slice(24);
const token1        = '0x' + w(4).slice(24);
const amount1       = BigInt('0x' + w(5));
const protocolTake1 = BigInt('0x' + w(6));
```

Decimals come from the token contracts, not from the log. Scale with integer
arithmetic rather than floats: at `BPS_DENOMINATOR` granularity a double loses
precision well before the contract does.
