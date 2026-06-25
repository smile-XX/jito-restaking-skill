# Jito (Re)staking Skill

AI coding skill for Jito Restaking covering Node Consensus Networks (NCNs), Vault Receipt Tokens (VRTs), operator registration, stake delegation, and restaking reward flows on Solana.

## Installation

```bash
npx skills add https://github.com/YOUR_GITHUB_USERNAME/jito-restaking-skill
```

## What This Skill Covers

- **NCN Lifecycle** — initialize, configure, and manage Node Consensus Networks
- **Vault Operations** — create vaults, mint/burn VRTs, delegate stake to operators
- **Operator Management** — register operators, opt into NCNs, manage operator state
- **Stake Delegation** — delegate, cooldown, and withdraw stake across the restaking system
- **Reward Flows** — understand epoch-based reward distribution and slashing mechanics
- **TypeScript SDK** — use `@jito-foundation/restaking-sdk` and `@jito-foundation/vault-sdk`

---

## Core Concepts

### Architecture

Jito Restaking consists of two on-chain programs:

| Program | Address | Purpose |
|---|---|---|
| Restaking Program | `RestkWeAVL8fRGgzhfeoqFhsqKRchg6aa1XrcH96z4Q` | Registry for NCNs and Operators |
| Vault Program | `Vau1t6sLNxnzB7ZDsef8TLbPLfyZMYXH8WTNqUdm9g8` | Manages tokenized stake (VRTs) |

### Key Entities

- **NCN (Node Consensus Network)** — A decentralized service that operators run off-chain and coordinate on-chain. Examples: oracle networks, ZK proof generators, data validators.
- **Operator** — A node that opts into one or more NCNs, executes off-chain tasks, and submits votes on-chain.
- **Vault** — Holds deposited tokens, issues VRTs (Vault Receipt Tokens), and delegates stake to operators.
- **VRT (Vault Receipt Token)** — SPL token representing a user's proportional claim on vault assets.
- **Staker** — End user who deposits tokens into a vault to earn restaking yield.

### NCN Lifecycle Phases

```
Setup → Warm-up (1 epoch) → Operation → Maintenance
```

1. **Setup** — NCN admin initializes NCN account, vaults and operators opt in, NCN approves them
2. **Warm-up** — 1 full epoch for stake to activate after all three parties connect
3. **Operation** — Operators execute off-chain tasks, submit signed votes on-chain
4. **Maintenance** — Reward distribution, slashing, protocol upgrades

---

## TypeScript SDK Setup

```bash
npm install @jito-foundation/restaking-sdk @jito-foundation/vault-sdk @solana/kit
```

### Initialize RPC Client

```typescript
import { createSolanaRpc, address } from "@solana/kit";

const rpc = createSolanaRpc("https://api.mainnet-beta.solana.com");
// Or use a premium RPC like Helius for production
```

---

## Vault Operations

### Fetch Vault Config

```typescript
import { address, createSolanaRpc } from "@solana/kit";
import { fetchConfig } from "@jito-foundation/vault-sdk";

const rpc = createSolanaRpc("https://api.mainnet-beta.solana.com");

// Vault Program config account (mainnet)
const configPubkey = address("UwuSgAq4zByffCGCrWH87DsjfsewYjuqHfJEpzw1Jq3");
const config = await fetchConfig(rpc, configPubkey);
console.log("Vault config:", config);
```

### Fetch a Specific Vault

```typescript
import { fetchVault } from "@jito-foundation/vault-sdk";

const vaultAddress = address("YOUR_VAULT_ADDRESS");
const vault = await fetchVault(rpc, vaultAddress);

console.log("VRT mint:", vault.data.vrtMint.toString());
console.log("Supported mint:", vault.data.supportedMint.toString());
console.log("Total deposited:", vault.data.tokensDeposited.toString());
console.log("VRT supply:", vault.data.vrtSupply.toString());
```

### Mint VRTs (Deposit into Vault)

```typescript
import {
  getMintToInstruction,
  getInitializeVaultInstruction,
} from "@jito-foundation/vault-sdk";
import { sendAndConfirmTransaction } from "@solana/kit";

// Deposit tokens into a vault to receive VRTs
// Amount in lamports/token units
const depositAmount = BigInt(1_000_000); // 1 token (6 decimals)

// The vault SDK provides the instruction builder
// Refer to: https://github.com/jito-foundation/restaking for full instruction set
```

---

## NCN Operations

### Fetch NCN Config

```typescript
import { address, createSolanaRpc } from "@solana/kit";
import { fetchConfig } from "@jito-foundation/restaking-sdk";

const rpc = createSolanaRpc("https://api.mainnet-beta.solana.com");

// Restaking Program config account (mainnet)
const configPubkey = address("4vvKh3Ws4vGzgXRVdo8SdL4jePXDvCqKVmi21BCBGwvn");
const config = await fetchConfig(rpc, configPubkey);
console.log("Restaking config:", config);
```

### Fetch an NCN

```typescript
import { fetchNcn } from "@jito-foundation/restaking-sdk";

const ncnAddress = address("YOUR_NCN_ADDRESS");
const ncn = await fetchNcn(rpc, ncnAddress);

console.log("NCN admin:", ncn.data.admin.toString());
console.log("Operator count:", ncn.data.operatorCount.toString());
console.log("Vault count:", ncn.data.vaultCount.toString());
```

### Fetch an Operator

```typescript
import { fetchOperator } from "@jito-foundation/restaking-sdk";

const operatorAddress = address("YOUR_OPERATOR_ADDRESS");
const operator = await fetchOperator(rpc, operatorAddress);

console.log("Operator admin:", operator.data.admin.toString());
console.log("NCN count:", operator.data.ncnCount.toString());
console.log("Vault count:", operator.data.vaultCount.toString());
```

---

## Stake Delegation Flow

### Complete Delegation Lifecycle

```
User deposits tokens → Vault issues VRTs
Vault admin delegates → Operator receives stake
Operator executes NCN tasks → Votes submitted on-chain
Consensus reached → Rewards distributed
User requests withdrawal → Cooldown period (1 epoch) → Withdraw
```

### Cooldown and Withdrawal

```typescript
// Withdrawals require a cooldown of 1 full epoch (defined by NCN)
// After cooldown, call the withdraw instruction

// Key timing rules:
// - Warm-up: 1 full epoch AFTER the current partial epoch
// - Cooldown: 1 full NCN-defined epoch
// - Slashing: Can occur during cooldown period

// Always check epoch timing before withdrawals:
const epochInfo = await rpc.getEpochInfo().send();
console.log("Current epoch:", epochInfo.epoch);
console.log("Slot in epoch:", epochInfo.slotIndex);
console.log("Slots per epoch:", epochInfo.slotsInEpoch);
```

---

## Devnet Testing

```typescript
import { address, createSolanaRpc } from "@solana/kit";
import { fetchConfig } from "@jito-foundation/restaking-sdk";

// Use devnet for testing
const rpc = createSolanaRpc("https://api.devnet.solana.com");

// Devnet config addresses
const restakingConfigPubkey = address("4vvKh3Ws4vGzgXRVdo8SdL4jePXDvCqKVmi21BCBGwvn");
const vaultConfigPubkey = address("UwuSgAq4zByffCGCrWH87DsjfsewYjuqHfJEpzw1Jq3");

const config = await fetchConfig(rpc, restakingConfigPubkey);
console.log("Config:", config);
```

---

## Common Patterns

### Check if Operator is Active for an NCN

```typescript
import {
  fetchOperator,
  fetchNcnOperatorState,
} from "@jito-foundation/restaking-sdk";

// NCNOperatorState tracks the relationship between NCN and Operator
// States: Inactive → WarmingUp → Active → CoolingDown
const operatorNcnStatePda = /* derive PDA */ null;

// Always verify both sides have opted in before assuming active status
// NCN must approve operator AND operator must approve NCN
```

### Error Handling

```typescript
try {
  const vault = await fetchVault(rpc, vaultAddress);
  // process vault
} catch (error) {
  if (error.message?.includes("AccountNotFound")) {
    console.error("Vault account does not exist at this address");
  } else if (error.message?.includes("InvalidAccountOwner")) {
    console.error("Account is not owned by the Vault program");
  } else {
    throw error;
  }
}
```

---

## Key Resources

| Resource | URL |
|---|---|
| Official Docs | https://docs.restaking.jito.network/ |
| GitHub Repo | https://github.com/jito-foundation/restaking |
| Restaking SDK (npm) | https://www.npmjs.com/package/@jito-foundation/restaking-sdk |
| Vault SDK (npm) | https://www.npmjs.com/package/@jito-foundation/vault-sdk |
| Jito TS SDK (bundles/MEV) | https://github.com/jito-labs/jito-ts |
| Jito Discord | https://discord.gg/jito |

---

## Important Notes

- **Non-custodial**: The restaking system never takes custody of user assets; all stake delegations require multi-party opt-in.
- **Epoch timing**: Warm-up and cooldown periods are epoch-based. Always fetch current epoch info before timing-sensitive operations.
- **Slashing risk**: Stake in cooldown can still be slashed. Make users aware of this before initiating withdrawals.
- **VRT pricing**: VRT-to-underlying ratio changes as rewards accrue or slashing occurs. Never assume 1:1 peg.
- **Program upgrades**: Both programs have upgrade authorities. Check the Jito governance docs for scheduled upgrades.
- **MEV vs Restaking**: `jito-ts` SDK is for bundle submission and MEV (tip accounts, block engine). `restaking-sdk` / `vault-sdk` are for restaking. They are separate products.
