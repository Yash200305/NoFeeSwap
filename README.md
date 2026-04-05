# NoFeeSwap - Senior Full-Stack Engineering Submission

## ⚠️ Transparency Statement
As required by the assignment guidelines, here is the status of the implementation:

* [cite_start]**Task 1: Protocol Deployment**: **Complete** [cite: 20-28]. Core, Delegatee, Operator, and Mock Tokens are deployed and functional on a local Anvil node.
* [cite_start]**Task 2a: Wallet Integration**: **Complete** [cite: 31-34]. Full MetaMask support with transaction lifecycle management (pending/reverted states).
* [cite_start]**Task 2b: Initialize Liquidity Pool**: **Complete** [cite: 35-43]. Successfully implemented the advanced **Dispatch Pattern** to interface with the logic delegatee.
* [cite_start]**Task 2c & 2d: Liquidity & Swaps**: **Partially Complete** [cite: 44-50]. Frontend logic for `unlock`, `modifyBalance`, and `swap` is implemented. Final execution was limited by local node synchronization.
* [cite_start]**Task 3: Mempool Bot**: **Omitted** [cite: 51-65]. Focused exclusively on senior-level frontend infrastructure and protocol integration.

---

## 🛠 Prerequisites
* [cite_start]**Foundry / Anvil**: Local blockchain environment[cite: 23].
* **Node.js (v18+)**: For the Next.js frontend.
* **MetaMask**: Configured for `http://127.0.0.1:8545` (Chain ID: 1338).

---

## 🚀 Step-by-Step Setup
[cite_start]Follow these steps to reproduce the environment exactly [cite: 71, 73-74].

### 1. Launch Local Blockchain
In your first terminal, start the simulator:
```bash
anvil --chain-id 1338
```

### 2. Deploy Core Protocol
In your second terminal (navigate to `/core`):
```bash
forge script scripts/DeployLocal.s.sol --rpc-url http://127.0.0.1:8545 --broadcast --private-key 0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80
```

### 3. Deploy Operator Contract
In your third terminal (navigate to `/operator`):
```bash
forge script scripts/DeployOperator.s.sol --rpc-url http://127.0.0.1:8545 --broadcast --private-key 0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80
```

### 4. Authorize the Operator Contract
**Critical:** You must authorize the Operator to move tokens within the Core protocol. Run this command from the `core` directory:
```bash
cast send 0x5FC8d32690cc91D4c39d9d3abcBD16989F875707 "setOperator(address,bool)" 0x2279B7A0a67DB372996a5FaB50D91eAA73d2eBe6 true --rpc-url http://127.0.0.1:8545 --private-key 0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80
```

### 5. Launch the Frontend
Navigate to `/frontend` and run:
```bash
npm install
npm run dev
```

---

## 🏗 Architectural Overview
This submission demonstrates an understanding of the **Singleton-Delegatee** pattern used in the NoFeeSwap protocol.

### The Dispatch Pattern
The `Nofeeswap.sol` contract is a storage-only shell. It does not contain an `initialize` function.
* **Logic Routing**: The frontend uses `encodeFunctionData` to package initialization parameters into a `bytes` payload.
* **Execution**: This payload is sent to the Core's `dispatch` function, which uses a `delegatecall` to execute the logic inside the Delegatee contract.

### Token Sorting (Tag Order)
To comply with the protocol's `TagsOutOfOrder` requirement, the frontend implementation automatically sorts token addresses to ensure `tag0 < tag1` before every transaction, preventing state-level reverts.

---

## ⚠️ Known Limitations
* **Local Node Sync**: Anvil/MetaMask nonce mismatches were observed after resets. This requires clearing MetaMask activity data to maintain sync.
* **Kernel Math**: Complex "Concentrated" liquidity kernels require precise math alignment with the `curveArray`. The UI currently prioritizes "Uniform" kernels for stability.
