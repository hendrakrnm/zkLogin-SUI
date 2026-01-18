# SUI zkLogin Demo

This project demonstrates the implementation of **zkLogin (Zero Knowledge Login)** on the **Sui blockchain** using **Next.js**. It allows users to authenticate using their Google accounts, generate Zero-Knowledge Proofs (ZK Proofs), and execute transactions on the Sui network without managing private keys directly.

> **Note**: This project is based on the source code from [https://github.com/juzybits/polymedia-zklogin-demo](https://github.com/juzybits/polymedia-zklogin-demo).

## 1. Project Explanation

This application serves as a practical example of how to integrate Web2 authentication (Google) with Web3 capabilities (Sui Blockchain) using zkLogin.

**Key Concepts:**
*   **zkLogin**: A primitive in Sui that enables users to send transactions from a Sui address using an OAuth provider (like Google) instead of a traditional private key.
*   **Non-Custodial**: Even though users logs in with Google, Google does not have control over the user's assets.
*   **Ephemeral Keys**: Temporary keys are created in the browser for the session, ensuring distinct security boundaries.

## 2. Expected Output

When running this application, users can expect the following flow and outputs:

1.  **Login Interface**: A "Login with Google" button.
2.  **Authentication**: A standard Google OAuth popup window.
3.  **Dashboard**: After successful login:
    *   **Sui Address**: Displays the user's specific Sui address derived from their Google account.
    *   **Balance**: Shows the current SUI balance (on Devnet).
    *   **Transaction Controls**: Options to request test tokens (Faucet) and send a transfer transaction.
4.  **Transaction Success**: A confirmation that a transaction has been successfully signed and executed on the blockchain without a wallet extension.

## 3. Purpose and Benefits

The primary goal of this project is to showcase how blockchain applications can achieve mass adoption by removing complex onboarding barriers.

*   **Improved User Experience (UX)**: Users do not need to install browser wallets (like Sui Wallet) or manage 12-word seed phrases. They can use familiar login methods.
*   **Security**: Leverages Zero-Knowledge Proofs to verify identity without revealing sensitive underlying data to the blockchain validators.
*   **Developer Friendly**: Demonstrates how to use `@mysten/sui` and `@mysten/sui/zklogin` SDKs in a modern React/Next.js environment.

## 4. Example Output

### User View
1.  **Home Screen**:
    > [ Button: Login with Google ]

2.  **After Login**:
    > **User**: user@example.com
    > **Address**: 0x123...abc
    > **Balance**: 0.5 SUI
    >
    > [ Button: Send Transaction ] [ Button: Logout ]

### Code Logic Output (Console)
```json
{
  "provider": "Google",
  "jwt": "eyJhbGciOiJ...",
  "salt": "12345...",
  "zkProof": { "im-proof": "..." },
  "transactionDigest": "Eu7..."
}
```

## 5. Architecture

The following diagram illustrates the simplified flow of the zkLogin process in this application.

```mermaid
sequenceDiagram
    participant User
    participant App as Web App (Next.js)
    participant Google as Google Identity Provider
    participant Salt as Salt Service
    participant Prover as ZK Prover Service
    participant Sui as Sui Blockchain

    Note over User, App: 1. Initialization
    User->>App: Clicks "Login with Google"
    App->>User: Generates Ephemeral Keypair (Session Key)

    Note over User, Google: 2. Authentication
    User->>Google: Authenticates (OAuth 2.0)
    Google-->>App: Returns JWT (ID Token) with nonce (Ephemeral Public Key)

    Note over App, Salt: 3. Salt Retrieval
    App->>Salt: Requests User Salt (based on JWT)
    Salt-->>App: Returns User Salt

    Note over App, Prover: 4. Proof Generation
    App->>Prover: Sends JWT, Ephemeral PubKey, Salt, etc.
    Prover-->>App: Returns Zero-Knowledge Proof (ZK Proof)

    Note over User, Sui: 5. Transaction
    User->>App: Initiates Transaction (e.g., Transfer)
    App->>App: Signs Transaction with Ephemeral Private Key
    App->>Sui: Submits Transaction + ZK Proof
    Sui-->>App: Verifies Proof & Executes Transaction
```

## Setup & Run

### Prerequisites
*   Node.js (v18+)
*   Google Cloud Console Project (Client ID)

### Configuration
1.  Copy/Rename `config.example.json` to `config.json` (if applicable) or edit `src/config.json`.
2.  Set your `CLIENT_ID_GOOGLE`.

```json
{
    "URL_ZK_PROVER": "https://prover-dev.mystenlabs.com/v1",
    "URL_SALT_SERVICE": "/dummy-salt-service.json",
    "CLIENT_ID_GOOGLE": "YOUR_CLIENT_ID"
}
```

### Run
```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the demo.

source : https://github.com/juzybits/polymedia-zklogin-demo
