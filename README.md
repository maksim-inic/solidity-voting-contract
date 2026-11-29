# Solidity Voting Contract

A proposal & voting smart contract written in Solidity, built during the Solidity Fundamentals course (MCCE).

## Deployment

| | |
|---|---|
| **Network** | Ethereum Sepolia Testnet (Chain ID 11155111) |
| **Contract address** | `0x13624928e0AB53F6bFC573f19DdE6F6defAF25D9` |
| **Etherscan** | [View on Sepolia Etherscan](https://sepolia.etherscan.io/address/0x13624928e0AB53F6bFC573f19DdE6F6defAF25D9) |
| **Verified source** | [View on Sourcify](https://repo.sourcify.dev/11155111/0x13624928e0AB53F6bFC573f19DdE6F6defAF25D9/) |

Goerli and Rinkeby (mentioned in the course) are deprecated, so the contract was deployed to Sepolia, the recommended Ethereum testnet for application development.

## How it works

- The **owner** (deployer) creates proposals with a title, a description and a vote limit
- Other users vote once per proposal:
  - `1` = approve
  - `2` = reject
  - `0` = pass
- The proposal ends automatically when the vote limit is reached, or the owner can terminate it early
- The owner cannot vote on their own proposals

### Functions

| Function | Type | Description |
|---|---|---|
| `create(title, description, total_vote_to_end)` | execute, owner only | Creates a new proposal |
| `vote(choice)` | execute | Votes on the current proposal |
| `terminateProposal()` | execute, owner only | Ends the current proposal early |
| `setOwner(new_owner)` | execute, owner only | Transfers ownership |
| `getCurrentProposal()` | view | Returns the current proposal |
| `getProposal(number)` | view | Returns a proposal by its id |
| `isVoted(address)` | view | Checks if an address has voted on the current proposal |

## Custom changes compared to the course

- **Title:** proposals have a `title` field in addition to the description
- **Custom state logic:** a proposal succeeds if at least **60%** of all cast votes are approve votes. Pass votes count towards the total, so they act like a "soft no". Since Solidity has no decimals, the check is `approve * 100 >= total * 60`
- **Bugfix – voter reset:** the voter list is reset on every new proposal, so a terminated proposal no longer blocks its voters from voting on the next one
- **Bugfix – vote limit:** `create` requires a vote limit > 0 to prevent an underflow in `vote`

## Testing

**Remix VM (Osaka):**
- `create` works for the owner and reverts for other accounts
- Voting with multiple accounts, double votes revert
- Proposal ends automatically at the vote limit (e.g. votes 1,1,1,2,0 with limit 5 → 60% approve → `current_state = true`, `is_active = false`)
- `terminateProposal` works for the owner only
- Voter reset: an account that voted on a terminated proposal can vote again on the next one
- `getProposal` / `getCurrentProposal` return the correct data

**Sepolia:**
- Contract deployed and a proposal created on-chain, read back with `getProposal(1)`

## Project structure

```
contracts/
  ProposalContract.sol
README.md
```