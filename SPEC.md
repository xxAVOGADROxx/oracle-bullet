# Oracle-Bullet: specification

**Status:** design, presented to the Charli3 engineering team in 2024. Not implemented.
**Author:** José Luis Seraquive Cuenca.
**Base:** the Bullet account-abstraction framework for Cardano (not my work).

## 1. Problem

Charli3's main oracle is a set of Haskell (Plutus) validators. Each feed keeps
its state in several UTxOs: an *Aggregate* UTxO with the current price, an
*Oracle Settings* UTxO, a *Reward* UTxO and one or more *Node* UTxOs. Every
operation (a node update, an aggregation, a settings edit) must spend some of
these UTxOs, and on Cardano **each spent script input runs its own validator**.

Two costs follow from this:

1. **Repeated validation.** When a transaction spends A, B and C and the rule is
   "if A is spent, C must also be spent", the same cross-input check runs in A's,
   B's and C's validators. The cost grows with the number of inputs.
2. **One address per pair.** Each price pair lives at its own set of contract
   addresses, so consumers and operators deal with many scripts, and a consumer
   cannot cheaply ask for several things in one transaction.

## 2. Background: Bullet and the zero-withdrawal trick

Cardano lets any transaction include a **withdrawal** from a stake credential.
If that credential is a script, the script must approve the withdrawal, **even
when the amount is 0 ADA** and nothing was ever staked.

Bullet uses this as a dispatch point:

- Each spend validator becomes a **tiny proxy**. It only checks that the
  transaction also contains a 0-ADA withdrawal from a specific stake validator.
- The **stake validator** runs **once per transaction** and checks the shared
  logic for all inputs together ("spend A, B and C").

In short, instead of each validator asking every other validator, the proxy
says *"go ask the validator in charge"*, and that validator answers once.

## 3. Design

### 3.1 State

| UTxO | Role |
|---|---|
| Aggregate UTxO | Current aggregated value of a feed |
| Channel Settings UTxO | Feed parameters: deviation threshold, authorized nodes, etc. Replaces Oracle Settings |
| Cost Pool UTxO | Cost of reading the data and the reward payment. Replaces Reward |
| Node UTxO(s) | Per-node submissions |
| **Vault UTxO** | New. The account that holds a user's or operator's funds |
| **Parallel / Sequential Nonce UTxO** | New. Makes every signed intent single-use |

The design also moves from *several contract addresses for several pairs* to
**one contract address for several pairs**. The slides compare three layouts:
1 aggregate state per pair, 1 aggregate state for N pairs, and M aggregate
states for N pairs.

### 3.2 Multi-chain view

Feed settings and node data originate on a Substrate partner chain and are
relayed to Cardano. On Cardano, a Channel Settings NFT anchors one price feed
(A/B), with its settings and its cost pool. The slides show the case of one pair
and of three pairs.

### 3.3 Intents

A user does not call validators directly. They sign an **intent**, for example:

- *"I want the ADA/USD price."*
- *"I want the ADA/USD price and I pay with C3."*
- *"I want to move X tokens from my vault to address Y."*

The proxy routes each intent to the validators that implement it (Get ADA/USD,
Pay ADA as reward, Pay C3 as reward). Several intents can be combined in one
transaction.

### 3.4 Vault

The vault is a "wallet" where nothing moves without approval. It uses the two
halves of a Cardano address:

- **Payment credential (spend):** token management and a control datum, for
  example an M-of-N multi-signature set. Schnorr, ECDSA (secp256k1) and Ed25519
  signatures were considered.
- **Stake credential (withdraw):** the zero-withdrawal proxy, which dispatches
  the intents.

Flow:

1. **Sign.** The wallet builds an intent that describes the new vault output
   (X tokens go to address Y) and signs it.
2. **Submit.** A transaction spends the vault UTxO and includes a 0-ADA
   withdrawal that routes to the authorization validator, which checks the
   signatures against the control datum and checks that the outputs match the
   intent.

### 3.5 Replay protection

Intents are **signed redeemers**, and a signature on its own can be replayed: the
same intent could be submitted twice. To stop this, every intent carries a
**nonce**, an integer sequence number. The authorization validator accepts an
intent only if its nonce matches the one stored in the Sequential Nonce UTxO,
and the transaction must write back the nonce plus one. A *parallel* nonce
variant (several independent nonce lanes) allows unrelated intents to proceed
without waiting for each other. This follows the approach of an existing Iagon
contract.

## 4. Threat model

This section is my analysis of the design, not part of the original slides.

| Threat | Mitigation in the design | Open questions |
|---|---|---|
| Replay of a signed intent | Sequential nonce consumed and incremented in the same tx | The signed message must include the nonce, the vault identity and the network, or a signature could be reused on another vault or on testnet |
| Unauthorized vault spend | M-of-N multi-signature control datum checked by the authorization validator | Signer rotation: how the control datum changes, and who signs that change |
| Proxy bypass | Spend proxy requires a withdrawal from one fixed stake script hash | That hash must be fixed when the proxy is compiled, never read from the redeemer |
| Intent does not match the tx | Validator compares the real outputs with the signed intent | Partial matches: extra outputs that drain value must be rejected |
| Malicious or stale node data | Inherited from the main oracle: authorized nodes, deviation rules, aggregation | Data relayed from the partner chain is only as safe as the bridge's multi-signature |
| Nonce contention | Parallel nonce lanes | How many lanes, and how a wallet picks one |
| Signature scheme pitfalls | Standard on-chain verification builtins | ECDSA needs low-s normalization to avoid malleability; never reuse one key across schemes |

## 5. Status and what is missing

The design was presented to the team and not implemented. A full implementation
would need: the concrete datum and redeemer types, the signed-message encoding,
the signer-rotation procedure, cost benchmarks against the current Haskell
oracle, and property-based tests for every row of the threat model.
