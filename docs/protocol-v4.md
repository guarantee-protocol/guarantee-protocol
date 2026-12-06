# Protocol v4: current Solidity behavior

This document describes the policy v4 implementation in [`solidity-escrow`](https://github.com/guarantee-protocol/solidity-escrow). It is not a promise of production availability, a formal specification, or a security audit. Confirm behavior against the contract source before relying on it.

## Participants and agreement data

- **Client:** creates and funds the agreement; may approve submitted delivery.
- **Provider:** accepts the agreement and may submit delivery evidence.
- **Fee recipient:** receives the protocol fee as a withdrawable credit.
- **Token:** an immutable ERC-20 set at deployment; it must report six decimals.

The agreement stores a provider address, amount, funding deadline, delivery deadline, review period, and nonzero `termsHash`. The full human-readable agreement and evidence are not stored by the contract. The parties must exchange and preserve those materials separately.

Creation is permissionless and has no token allowance or creation fee. The client and provider must be different nonzero addresses. The principal must be at least `1e6` token base units (one token at six decimals). The funding deadline must be in the future, the delivery deadline must follow it, and the review period must be greater than zero and at most 365 days.

## State machine

```text
Proposed -> Accepted -> Funded -> Submitted -> Closed
```

| Transition | Authorized action | Conditions |
|---|---|---|
| Create -> `Proposed` | Client creates | Terms pass validation |
| `Proposed` -> `Accepted` | Provider accepts | Before funding deadline |
| `Accepted` -> `Funded` | Client funds | Before funding deadline; exact token amount received |
| `Funded` -> `Submitted` | Provider submits evidence hash | Before delivery deadline; nonzero hash |
| `Submitted` -> `Closed` | Client approves | Any time after submission |
| `Submitted` -> `Closed` | Anyone calls `claimAfterReview` | Review period has elapsed |
| `Funded` -> `Closed` | Anyone calls `refundAfterMissedDeadline` | Delivery deadline has elapsed without submission |
| `Funded` or `Submitted` -> `Closed` | Client and provider both call `mutualCancel` | Both cancellation votes are required |

Funding and delivery must occur strictly before their respective deadlines. Timeout routes are available at the deadline (`>=`). A cancellation vote cannot be revoked and does not pause timers; the second party's vote closes the agreement.

## Settlement and withdrawals

For principal `P`, the fee is:

```text
fee = min(floor(P * 150 / 10,000), 10 * 10^6)
```

The fee is charged on every funded closure:

- Approval or claim after review: provider credit is `P - fee`.
- Missed-delivery refund or mutual cancellation: client credit is `P - fee`.
- Fee recipient credit is `fee`.

Settlement does not transfer tokens to recipients. It records withdrawable credits; each recipient must call `withdraw` separately. Token transfers occur when funding and withdrawal happen. Funding checks that the escrow's balance increases by the requested amount. Tokens that deliver less than that amount are rejected; sender-side fees or other nonstandard token behavior may not be detected and are unsupported. Rebasing tokens are unsupported.

The token, fee rate, and fee recipient are immutable for each deployed contract. There is no owner, proxy, administrator withdrawal, or in-place upgrade path. A changed policy requires a new deployment; existing agreements remain governed by their original contract.

## Limitations and risk boundaries

- There is no arbitrator or dispute route. A client who disagrees with submitted delivery cannot stop the provider from claiming after the review period.
- A delivery evidence hash is a commitment to bytes, not proof that the work was delivered or is correct.
- Without an appointed dispute mechanism, the contract cannot evaluate service quality or resolve disagreements.
- Mutual cancellation requires both parties. One party's cancellation vote is irrevocable but does not stop timers.
- A lost or inaccessible wallet can prevent its owner from taking an action or withdrawing.
- Addresses, amounts, events, and transaction history are public on-chain.
- External RPCs, wallets, token behavior, chain availability, and user handling of off-chain agreement data are outside the contract's control.
- Local unit, fuzz, and invariant tests are useful checks, not exhaustive verification or an independent audit.

## Test and deployment status

The repository includes Foundry tests for authorization, deadlines, fee boundaries, settlement paths, withdrawals, deployment guards, fuzzed cases, and selected solvency invariants. Test tokens are valueless mocks.

Policy v4 contracts are deployed on nine EVM mainnets. The [deployment record](deployments.md) lists the addresses and deployment transaction hashes; receipts, contract code and policy parameters were checked against the configured addresses on 2026-12-06. Deployment and these checks do not establish an independent audit, production acceptance by real users, or safety for real funds. Verify the current on-chain state before relying on a contract.
