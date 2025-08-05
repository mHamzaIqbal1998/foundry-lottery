# Foundry Lottery (Raffle) Project

## Overview

This project implements a decentralized Raffle (Lottery) smart contract using Solidity and the Foundry development framework. The Raffle contract allows users to enter a lottery by paying an entrance fee, and periodically selects a random winner using Chainlink VRF (Verifiable Random Function) for provable fairness.

- **Author:** mhamzaiqbal1998
- **Key Features:**
  - Users can enter the raffle by sending ETH.
  - Chainlink VRF is used to select a random winner.
  - Automated upkeep using Chainlink Automation.
  - Fully tested with Foundry.

## Prerequisites

- [Foundry](https://book.getfoundry.sh/) (for Solidity development, testing, and deployment)
- Node.js and npm (for scripting, if needed)
- A funded Ethereum wallet (for deploying to testnets/mainnet)
- Chainlink VRF subscription (for randomness on testnet/mainnet)
- Environment variables for RPC URLs and private keys (see `.env`)

## Installation

Clone the repository and install dependencies:

```bash
git clone <repo-url>
cd foundry-lottery
forge install
```

Or use the provided Makefile:

```bash
make install
```

## Usage

### Build

```bash
forge build
# or
make build
```

### Test

Run all tests using Foundry:

```bash
forge test
# or
make test
```

### Format

```bash
forge fmt
# or
make format
```

### Local Development

Start a local Anvil node:

```bash
anvil -m 'test test test test test test test test test test test junk' --steps-tracing --block-time 1
# or
make anvil
```

### Deploy

Deploy to a local or testnet network:

```bash
# Local (default)
make deploy

# Sepolia testnet (requires .env with SEPOLIA_RPC_URL, ETHERSCAN_API_KEY, etc.)
make deploy ARGS="--network sepolia"
```

### Chainlink VRF Setup

To use Chainlink VRF, you need to:
- Create a subscription
- Fund the subscription
- Add the deployed Raffle contract as a consumer

You can use the provided scripts:

```bash
make createSubscription
make fundSubscription
make addConsumer
```

## Project Structure

- `src/Raffle.sol` - Main Raffle contract
- `script/DeployRaffle.s.sol` - Deployment script
- `script/Interaction.s.sol` - Chainlink VRF subscription/consumer scripts
- `test/unit/RaffleTest.t.sol` - Unit tests
- `Makefile` - Common tasks and automation

## Environment Variables

Create a `.env` file in the root directory with the following (example for Sepolia):

```
SEPOLIA_RPC_URL=<your-sepolia-rpc-url>
ETHERSCAN_API_KEY=<your-etherscan-api-key>
PRIVATE_KEY=<your-private-key>
```

## Dependencies

- [foundry-rs/forge-std](https://github.com/foundry-rs/forge-std)
- [smartcontractkit/chainlink-brownie-contracts](https://github.com/smartcontractkit/chainlink-brownie-contracts)
- [transmissions11/solmate](https://github.com/transmissions11/solmate)
- [Cyfrin/foundry-devops](https://github.com/Cyfrin/foundry-devops)

## Continuous Integration

GitHub Actions are set up to:
- Check formatting
- Build contracts
- Run tests

See `.github/workflows/test.yml` for details.

## License

MIT
