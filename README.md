# Lottery Smart Contract (Solidity)

A simple Ethereum lottery smart contract built and tested using Remix IDE.

## Features
- Participants pay 1 ETH to join
- Manager-only winner selection
- Random winner using `keccak256`
- Winner receives the entire balance

## Tech Stack
- Solidity ^0.8.9
- Remix IDE
- MetaMask (for testing with injected provider)

## How to Run
1. Open Remix IDE ([https://remix.ethereum.org](https://remix.ethereum.org))
2. Paste the contract code into a new file `Lottery.sol`
3. Compile using Solidity compiler 0.8.9
4. Deploy using “Injected Provider - MetaMask”
5. Participate with 1 ETH and use `pickWinner()` to select a winner
