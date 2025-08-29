# remix-etherium
# Assignment 1: Secure ETH Transfer (Sepolia)

## Overview
This contract allows safe sending and receiving of SepoliaETH between two parties.
Both EOAs (Externally Owned Accounts) and Contracts can interact with it.

The contract ensures:
1. No account can send money on behalf of another account.
2. No account can send money if it does not have sufficient balance.

It supports all 4 transaction types:
- **EOA → EOA**
- **EOA → Contract**
- **Contract → EOA**
- **Contract → Contract**

---

## Functions

### 1. `deposit()`
- Allows an EOA or contract to deposit ETH into the contract.
- Updates internal balance mapping.
- Emits `Deposit` event.

### 2. `transfer(address to, uint256 amount)`
- Allows a sender to transfer ETH **inside the contract** to another EOA/contract.
- Ensures:
  - Only the sender can move their own balance.
  - Sender must have sufficient balance.
- Emits `Transfer` event.

### 3. `withdraw(uint256 amount)`
- Allows a sender to withdraw ETH from the contract back to their wallet.
- Follows **Checks-Effects-Interactions** pattern to prevent reentrancy.
- Reverts if balance is insufficient.

### 4. `balanceOf(address user)`
- Returns the internal balance of any address.

---

## Security Features
- **Authorization:** Only `msg.sender` can control their own balance.
- **Balance Check:** Transfers/withdrawals are only possible if the balance is sufficient.
- **No Direct Stealing:** No one can send funds from another account.
- **Reentrancy Safe:** Funds are deducted before sending ETH.

---

## Example Flow
1. **EOA → Contract**
   - Alice deposits ETH using `deposit()`.
2. **EOA → EOA**
   - Alice calls `transfer(bob, amount)`.
3. **Contract → EOA**
   - Another contract deposits ETH and later calls `withdraw()`.
4. **Contract → Contract**
   - A contract transfers ETH inside this contract to another contract’s balance.

---

## Deployment
1. Deploy `SecureTransfer.sol` on the **Sepolia testnet**.
2. Fund with SepoliaETH from an EOA.
3. Use `deposit()`, `transfer()`, and `withdraw()` to test transactions.

