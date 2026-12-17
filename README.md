# Foundry Setup

First Foundry project setup with a small Counter contract.

## Project Structure

- `src/Counter.sol` - the contract
- `script/DeployCounter.s.sol` - deploy script
- `test/Counter.t.sol` - tests

## Run

```
forge install foundry-rs/forge-std
forge build
forge test
```

## What I Understood

Foundry keeps contract, deploy script and tests in separate folders. `forge build` compiles the code and `forge test` runs the tests locally without deploying anywhere.
