# ModuLink Contract

A lightweight, permissionless daily engagement contract for the ModuLink ecosystem.

## Overview

`PINEngagement` is a Solidity smart contract that records one check-in per wallet per UTC day. It tracks:

- Total check-ins
- The current consecutive-day streak
- The last check-in day
- The last check-in timestamp

The contract stores no off-chain points or transferable reward tokens. Its data is intended to support off-chain applications and engagement systems.

## Contract

**File:** [`AgentIntelligence.sol`](./AgentIntelligence.sol)  
**Contract:** `PINEngagement`  
**License:** MIT  
**Solidity:** `^0.8.28`

## Public API

### `checkIn()`

Records a check-in for `msg.sender`.

- Anyone can call it without an administrator
- A wallet can check in once per UTC day
- A streak continues when check-ins occur on consecutive UTC days
- Missing a day resets the streak on the next check-in
- Emits `CheckedIn`

The contract reverts with `AlreadyCheckedIn(day)` if the wallet has already checked in today.

### `hasCheckedInToday(address account)`

Returns whether `account` has checked in during the current UTC day.

### `currentStreak(address account)`

Returns the wallet's active streak.

If a wallet has never checked in or has missed more than one UTC day, it returns `0`.

### `participation(address account)`

Public mapping getter generated for the `Participation` struct:

- `lastDay`
- `total`
- `streak`
- `lastTimestamp`

## Events and Errors

### `CheckedIn`

```solidity
event CheckedIn(
    address indexed user,
    uint256 indexed day,
    uint256 total,
    uint256 streak
);
```

Emitted after a successful check-in.

### `AlreadyCheckedIn`

```solidity
error AlreadyCheckedIn(uint256 day);
```

Returned when the caller attempts to check in more than once on the same UTC day.

## Example

```solidity
// Record today's check-in
PINEngagement engagement = PINEngagement(contractAddress);
engagement.checkIn();

// Check whether a wallet participated today
bool checkedIn = engagement.hasCheckedInToday(walletAddress);

// Read the wallet's active streak
uint256 streak = engagement.currentStreak(walletAddress);
```

## Solidity Compiler Configuration

The repository's [`settings.json`](./settings.json) configures compilation with:

- Solidity optimizer enabled
- 200 optimizer runs
- EVM target: `Paris`
- Metadata bytecode hash: `IPFS`
- CBOR bytecode metadata appended
- ABI and bytecode outputs enabled
- IR compilation disabled

## Security and Usage Notes

- The contract is non-payable and does not hold ETH
- It does not mint, transfer, or store on-chain reward assets
- All engagement records are public
- No administrator or privileged role is present
- UTC day boundaries are calculated using `block.timestamp / 1 days`
- The off-chain system using the contract must interpret and present participation data responsibly
- The contract should be audited before deployment to a production network

## License

MIT — see [`LICENSE`](./LICENSE).
