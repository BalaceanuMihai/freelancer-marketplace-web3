# Worklane — Web3 Freelance Marketplace

**Worklane** is a decentralized freelance marketplace prototype that connects clients and freelancers through an Ethereum smart-contract workflow. Clients can publish and fund projects, freelancers can take on available work, and project payments are held in an escrow contract until the client releases them after completion.

The application combines a React-based interface with Solidity smart contracts. MetaMask is used to connect a wallet and approve blockchain transactions, while the frontend reads project and wallet information directly from the deployed contracts.

> **Project status:** The repository is currently configured for local development with a Hardhat blockchain. The setup described below uses test ETH on a local network; it is not a mainnet deployment or a production payment service.

## ✨ Features

### 👥 Two Workspaces, One Wallet

Worklane provides two workspaces that use the same connected MetaMask account:

- **Client workspace** — create and fund projects, review projects posted by the connected account, cancel eligible projects, and release payments after completion.
- **Freelancer workspace** — explore projects posted by other accounts, take on an available project, and mark assigned work as completed.

The connected wallet address and its available balance are displayed in the wallet panel. Users can switch between the Client and Freelancer workspaces without creating a separate Worklane account.

![Worklane welcome screen](./screenshots/welcome-screen.png)

_Suggested screenshot: the initial Worklane welcome screen before connecting MetaMask._

### 📝 Create and Fund Projects

A client creates a project by entering a description and an ETH budget. The transaction is sent to the `FreelancerMarketplace` smart contract. The contract calculates the platform fee and deposits the remaining amount into escrow for that project.

The current contract configuration charges a **2% platform fee**. The fee is transferred to the configured fee recipient, and the net amount is locked in the `Escrow` contract.

![Worklane client workspace](./screenshots/client-workspace.png)

_Suggested screenshot: the connected Client workspace showing the project form, wallet panel, and at least one posted project._

### 🔎 Explore and Take on Projects

Freelancers can browse open projects created by other wallets. Taking on a project assigns it to the freelancer on-chain. The contract prevents the client from taking on their own project and prevents a second freelancer from claiming an already assigned project.

![Worklane freelancer workspace](./screenshots/freelancer-workspace.png)

_Suggested screenshot: the Freelancer workspace with at least one open project visible in the Explore open jobs list._

### 🔐 Escrow-Based Payments

Worklane uses a separate escrow contract to hold the net project amount until the work is completed and the client releases the payment.

The normal project lifecycle is:

1. The client creates a project and funds it with ETH.
2. The marketplace transfers the 2% platform fee to the configured fee recipient and deposits the remaining amount into escrow.
3. A freelancer takes on the open project.
4. The assigned freelancer marks the project as completed.
5. The client releases the payment. The escrow contract transfers the locked amount to the assigned freelancer.

A client can cancel a project only while it is still unassigned. In that case, the amount held in escrow is returned to the client. The platform fee already transferred at creation is not refunded.

The interface displays project states such as **Open**, **In progress**, **Awaiting payment**, **Paid**, and **Cancelled**.

![Worklane project lifecycle](./screenshots/project-lifecycle.png)

_Suggested screenshot: a project card showing a meaningful lifecycle state, such as In progress or Awaiting payment. A screenshot with more than one project can show multiple states at once._

### 🦊 MetaMask Integration

- Connect a MetaMask wallet to access the application.
- The frontend checks the active network and requests a switch to **Hardhat Local** when needed.
- Users approve project creation, assignment, completion, cancellation, and payment-release transactions through MetaMask.
- The wallet panel displays the connected address and balance.
- The **Disconnect from Worklane** button clears Worklane's saved reconnection preference and disconnects the app interface. It does not revoke the wallet connection from MetaMask itself.

### 🔔 Transaction Feedback

Worklane displays feedback for wallet connection and blockchain actions, including pending, successful, and failed transactions. Notifications are automatically dismissed after a short period.

## 🛠️ Tech Stack

| Component                  | Technology                                               |
| -------------------------- | -------------------------------------------------------- |
| Frontend framework         | React 19                                                 |
| Frontend language          | TypeScript 5.9                                           |
| Frontend tooling           | Vite 7                                                   |
| Styling                    | CSS                                                      |
| Blockchain language        | Solidity 0.8.28                                          |
| Smart-contract development | Hardhat 3                                                |
| Blockchain interaction     | ethers.js 6                                              |
| Wallet                     | MetaMask                                                 |
| Smart-contract library     | OpenZeppelin Contracts 5                                 |
| Contract tests             | Mocha, Chai, Hardhat network helpers and ethers matchers |
| Local blockchain           | Hardhat Network, Chain ID `31337`                        |

## 🧱 Smart Contract Architecture

The blockchain module contains two main contracts and a small Solidity library.

### `FreelancerMarketplace.sol`

The marketplace contract contains the project's business logic. It is responsible for:

- Creating projects and recording the client, freelancer, description, budget, and lifecycle flags.
- Calculating and transferring the platform fee.
- Assigning an open project to a freelancer.
- Allowing the assigned freelancer to mark a project as completed.
- Allowing the client to release payment after completion.
- Allowing the client to cancel an unassigned project.

### `Escrow.sol`

The escrow contract acts as the on-chain vault for project funds. It:

- Records the amount deposited for each project.
- Accepts deposits only from the configured marketplace contract.
- Releases the escrowed amount to the assigned freelancer when requested by the marketplace.
- Refunds the escrowed amount to the client when an eligible project is cancelled.

The escrow contract restricts its deposit, release, and refund operations to the marketplace contract.

### `FeeMath.sol`

This project-specific Solidity library provides helper functions for fee calculations and fee validation. The marketplace currently defines its platform fee as `200` basis points, equivalent to **2%**.

### Project flow

```text
                  Client wallet
                       |
                       | create project + send ETH
                       v
             FreelancerMarketplace
                  |          |
                  |          +------> Platform fee recipient
                  |
                  | net project amount
                  v
                    Escrow
                      ^
                      | release after completion
                      |
              Freelancer wallet

      Client can cancel an unassigned project
              and receive the escrow refund.
```

## ⚙️ How It Works

The frontend is a Vite application. It connects to the local blockchain through `ethers.js` and uses MetaMask as the transaction signer. Read operations, such as loading projects and checking balances, are performed through the configured JSON-RPC endpoint. Write operations are submitted through the connected MetaMask wallet.

The application does not use a separate centralized backend or database for the project lifecycle. Project records and escrow balances are managed by the smart contracts on the configured blockchain network.

### Important local-development behavior

The frontend is configured to use:

- RPC URL: `http://127.0.0.1:8545`
- Network: `Hardhat Local`
- Chain ID: `31337`
- Currency: `ETH`

The deployment script writes the local contract addresses to `blockchain/deployments/localhost.json`, which the frontend imports. Contract artifacts are generated when the blockchain project is compiled.

Restarting the local Hardhat node resets its in-memory blockchain state. After restarting it, deploy the contracts again before using the frontend. The projects and balances from the previous local session will not be present on the newly started chain.

## 📁 Project Structure

```text
freelancer-marketplace-web3/
├── blockchain/
│   ├── contracts/
│   │   ├── FreelancerMarketplace.sol
│   │   ├── Escrow.sol
│   │   └── libraries/
│   │       └── FeeMath.sol
│   ├── scripts/
│   │   └── deploy.ts
│   ├── test/
│   │   └── FreelancerMarketplace.test.ts
│   ├── deployments/
│   │   └── localhost.json        # generated by the deployment script
│   └── hardhat.config.ts
│
├── frontend/
│   ├── src/
│   │   ├── App.tsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.tsx
│   ├── index.html
│   └── package.json
│
└── README.md
```

## 🚀 Getting Started

### Prerequisites

Install the following tools:

- **Node.js 22.x** and npm
- **Git**
- **MetaMask** browser extension

The project has two separate Node.js packages: one in `blockchain/` and one in `frontend/`. Install dependencies in both directories.

### 1. Clone the repository

```bash
git clone https://github.com/BalaceanuMihai/freelancer-marketplace-web3.git
cd freelancer-marketplace-web3
```

### 2. Install blockchain dependencies and compile the contracts

```bash
cd blockchain
npm ci
npx hardhat compile
```

### 3. Run the smart-contract tests

From the `blockchain/` directory:

```bash
npx hardhat test
```

The test suite covers the platform-fee calculation, the complete project lifecycle, cancellation and refunds, project assignment rules, access control, and payment protection (including preventing payment before completion and preventing double payment).

### 4. Start the local Hardhat blockchain

Open a **first terminal** and run:

```powershell
cd .\blockchain
npx hardhat node
```

The local JSON-RPC endpoint is `http://127.0.0.1:8545`, and the chain ID is `31337`.

Keep this terminal open while using the application.

### 5. Deploy the smart contracts

Open a **second terminal** and run:

```powershell
cd .\blockchain
npx hardhat run .\scripts\deploy.ts --network localhost
```

The script deploys `Escrow` and `FreelancerMarketplace`, connects the escrow contract to the marketplace, and writes the deployed addresses to:

```text
blockchain/deployments/localhost.json
```

Run the deployment after the local Hardhat node has started. If the node is restarted, deploy the contracts again.

### 6. Install frontend dependencies and start Vite

Open a **third terminal** and run:

```powershell
cd .\frontend
npm ci
npm run dev
```

Vite normally serves the application at:

```text
http://localhost:5173/
```

Open that address in your browser.

### 7. Connect MetaMask to Hardhat Local

In MetaMask, add or select the following custom network:

| Setting         | Value                   |
| --------------- | ----------------------- |
| Network name    | Hardhat Local           |
| New RPC URL     | `http://127.0.0.1:8545` |
| Chain ID        | `31337`                 |
| Currency symbol | `ETH`                   |

Import two **local Hardhat test accounts** using the private keys printed by `npx hardhat node`:

- Use one account as the **Client**.
- Use a different account as the **Freelancer**.

The frontend can request the network switch when connecting, but the local Hardhat node must already be running. Use only the disposable test accounts generated by Hardhat for this local environment.

## 🧪 Example Usage

1. Start the Hardhat node, deploy the contracts, and launch the frontend.
2. Open Worklane and connect MetaMask using a local Hardhat test account.
3. In **Client workspace**, enter a project description and an ETH budget, then select **Create & fund project**.
4. Confirm the transaction in MetaMask. The project should appear in the client's project list, with its net amount held in escrow.
5. Switch MetaMask to a different local test account and reconnect.
6. Open **Freelancer workspace**, find the project in **Explore open jobs**, and select **Take this project**.
7. As the assigned freelancer, select **Mark completed** when the work is finished.
8. Switch back to the client account. The project should show that it is awaiting payment.
9. Select **Release payment** and confirm the transaction. The escrowed amount is transferred to the freelancer.

### Alternative: cancel an unassigned project

As the client, create and fund another project. Before any freelancer takes it on, select **Cancel & refund**. The net amount held in escrow is returned to the client. The platform fee charged when the project was created is not refunded.

## ✅ Quality Checks

From the repository root, frontend checks can be run with:

```powershell
npm --prefix .\frontend run lint
npm --prefix .\frontend run build
```

The production build runs TypeScript project checks before Vite creates the optimized frontend bundle.

Smart-contract checks can be run from `blockchain/`:

```bash
npx hardhat compile
npx hardhat test
```

## 🔒 Security and Usage Notes

- **Local development only:** the included frontend configuration points to a local Hardhat node. A public testnet or mainnet deployment requires a separate network configuration and deployment process.
- **Never use real funds with the sample Hardhat accounts.** Their private keys are publicly known development keys. Funds sent to those accounts on a live network can be lost.
- Never enter a wallet seed phrase or private key into the Worklane interface. MetaMask handles account access and transaction approvals.
- A project can be cancelled only by its client and only before a freelancer has been assigned.
- Payment release is restricted to the client and requires the freelancer to have marked the project as completed.
- The 2% fee is transferred at project creation; cancelling an unassigned project refunds the escrowed net amount, not the already transferred fee.
- Restarting Hardhat Network clears its in-memory state. Re-deploy the contracts before continuing local testing.

## 📸 Adding Screenshots

The README references four application screenshots stored in a `screenshots/` folder at the repository root. Create that folder and save your captures using these exact filenames:

```text
freelancer-marketplace-web3/
└── screenshots/
    ├── welcome-screen.png
    ├── client-workspace.png
    ├── freelancer-workspace.png
    └── project-lifecycle.png
```

Recommended captures:

1. **`welcome-screen.png`** — the initial welcome page with the Worklane branding and the Connect MetaMask button. Place this screenshot in the _Two Workspaces, One Wallet_ section, immediately after its introductory paragraph.
2. **`client-workspace.png`** — the connected Client workspace. Try to show the project creation form, Wallet panel, and at least one project in the client's project list. Place it in _Create and Fund Projects_.
3. **`freelancer-workspace.png`** — the Freelancer workspace with at least one project visible in Explore open jobs. Place it in _Explore and Take on Projects_.
4. **`project-lifecycle.png`** — a project card showing a useful state such as In progress, Awaiting payment, or Paid. Place it in _Escrow-Based Payments_.

For consistent screenshots, use a desktop browser at 100% zoom, keep the full application visible, and close developer tools and unrelated browser panels. Do not include seed phrases, private keys, or MetaMask recovery information in screenshots. Once the images are saved with the filenames above, the Markdown image links in this README will display them automatically.

---

Built as a Web3 freelance marketplace project to demonstrate Solidity smart contracts, escrow-based ETH payments, wallet integration, and a React frontend.
