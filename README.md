# **MoveRewards Protocol**

**On-chain fitness incentivization protocol leveraging Bitcoin’s security layer**

---

## **Overview**

**MoveRewards** is a **tokenized wellness and activity incentive ecosystem** built on **Stacks**, secured by **Bitcoin**.
The protocol rewards users for consistent physical activity, daily check-ins, and community engagement through verifiable on-chain actions. By blending **gamified achievements**, **streak tracking**, **staking mechanics**, and **peer-to-peer fitness challenges**, MoveRewards transforms healthy habits into measurable, decentralized financial value.

At its core, MoveRewards leverages **smart contracts** to verify, record, and reward user actions while maintaining **user privacy** and **trustless transparency**. All token flows, achievements, and challenges are handled through immutable contract logic.

---

## **Key Features**

* 🏃 **Activity-to-Earn Mechanics** – Earn MOVE tokens through verified daily check-ins, streaks, and achievements.
* 🏅 **Achievement System** – Unlock badges and milestones for fitness consistency and community participation.
* 🔁 **Streak Multipliers** – Maintain daily or weekly activity streaks to boost reward output.
* 🤝 **Referral Incentives** – Grow the ecosystem and earn tiered rewards for successful invitations.
* 💪 **Community Challenges** – Participate in peer-led challenges with pooled reward structures.
* 💎 **Staking Engine** – Stake MOVE tokens for time-locked yield with auto-compounding options.
* 🛒 **On-chain Marketplace** – Trade achievements in a transparent, fee-based open market.
* 🧱 **Governance Hooks** – Owner and parameter update functions for protocol calibration.
* ⚙️ **Emergency Controls** – Contract pause/unpause functionality for operational security.

---

## **System Overview**

| **Layer**                         | **Purpose**                                                                                                                             |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Bitcoin Layer (L1)**            | Provides base security and immutability for all MoveRewards state commitments via Stacks anchoring.                                     |
| **Stacks Smart Contract (L2)**    | Hosts MOVE token logic, achievement system, staking, marketplace, and challenge modules.                                                |
| **Off-Chain Activity Interfaces** | (Optional) External fitness oracles and mobile integrations submit verified activity data to interact with contract functions.          |
| **Users / Frontend Clients**      | End-users interact through a Stacks wallet or a mobile dApp interface that reads contract state (check-ins, streaks, badges, balances). |

---

## **Contract Architecture**

MoveRewards follows a **modular Clarity contract pattern**, grouping related logic into well-defined subsystems:

### 1. **Core Token Module**

* Defines the fungible token `move-token`.
* Provides mint, burn, and transfer primitives with authorization checks.
* `ft-mint?`, `ft-transfer?`, `ft-burn?` ensure controlled token supply expansion.

### 2. **Achievement & Reward System**

* Tracks per-user achievement counts and total network achievements.
* `reward-achievement` and `batch-reward` functions mint MOVE tokens based on milestone definitions.
* Includes dynamic badge assignment (`user-badges` map).

### 3. **Daily Check-in & Streak Engine**

* `claim-daily-reward` allows users to earn daily MOVE rewards.
* Integrates streak tracking and multiplier logic.
* Triggers the *Streak Master* achievement upon 30-day completion.

### 4. **Bonus System**

* Periodic reward claims: `claim-weekly-bonus`, `claim-monthly-bonus`.
* Reward thresholds depend on streak performance or achievement totals.

### 5. **Referral System**

* `refer-user` creates a verifiable referral tree capped at 10 referees.
* Tiered reward distribution based on referrer’s existing count.

### 6. **Challenge System**

* `create-challenge`, `join-challenge`, `complete-challenge` enable community competitions.
* Includes escrowed reward pools and capped participation.
* Automatic winner payouts via `distribute-challenge-reward`.

### 7. **Staking Module**

* `stake-tokens` locks MOVE tokens for yield generation.
* Dynamic reward rate calculation based on lock duration.
* `unstake-tokens` handles principal + interest return, with optional auto-compounding.

### 8. **Marketplace Module**

* Enables peer-to-peer trading of achievements.
* Includes marketplace fee logic and listing lifecycle control.
* Fee proceeds routed to contract address.

### 9. **Leaderboard & Scoring**

* Weighted scoring based on user achievements, streaks, and MOVE balance.
* Supports `update-leaderboard` for periodic recalculations.
* Accessible through `get-top-leaderboard`.

### 10. **Governance & Control**

* `update-parameters` allows owner to tune reward pool and streak multipliers.
* Emergency `pause-contract` and `unpause-contract` ensure operational resilience.

---

## **Data Structures**

| **Map / Var**                                 | **Purpose**                                                |
| --------------------------------------------- | ---------------------------------------------------------- |
| `user-achievements`, `user-streaks`           | Core user performance tracking                             |
| `achievement-types`                           | Registry of achievement categories with reward definitions |
| `active-challenges`, `challenge-participants` | Manages challenge state and participation                  |
| `user-stakes`                                 | Records staking positions with lock and rate details       |
| `marketplace-listings`                        | P2P listing data for achievement trades                    |
| `leaderboard-cache`                           | Cached leaderboard entries for efficient querying          |

---

## **Data Flow**

**Example: Daily Reward Claim**

```
User → Frontend → claim-daily-reward()
      ↓
Contract verifies day + streak
      ↓
Updates user streak + daily claim map
      ↓
Computes base reward + multiplier
      ↓
Mints MOVE tokens to user
```

**Example: Challenge Flow**

```
Creator → create-challenge()
Participants → join-challenge()
After end-block → complete-challenge()
→ Rewards distributed to winners
```

---

## **Deployment Parameters**

| **Parameter**          | **Default** | **Description**                       |
| ---------------------- | ----------- | ------------------------------------- |
| `daily-reward-pool`    | `u1000`     | Base reward per daily check-in        |
| `streak-multiplier`    | `u2`        | Reward boost for sustained streaks    |
| `base-reward-rate`     | `u5`        | Base staking reward rate (%)          |
| `marketplace-fee-rate` | `u5`        | Fee percentage for marketplace trades |

---

## **Security & Governance**

* **Owner-only** functions restricted by `err-owner-only` guard.
* **Contract pause** functionality mitigates risk during incidents.
* **No external calls** beyond standard `ft-*` primitives to minimize attack vectors.
* **Parameter tuning** through governance or owner proposals.

---

## **Read-Only Endpoints**

| Function                              | Description                       |
| ------------------------------------- | --------------------------------- |
| `get-user-stats(principal)`           | Returns all relevant user metrics |
| `get-user-stake(principal, stake-id)` | Retrieves stake info              |
| `get-marketplace-listing(uint)`       | View listing details              |
| `get-challenge(uint)`                 | Fetch challenge data              |
| `get-contract-params()`               | View core configuration variables |
| `get-top-leaderboard()`               | Returns top 10 ranked users       |

---

## **Technical Stack**

* **Language:** Clarity (Stacks Smart Contract Language)
* **Network:** Bitcoin-secured Stacks Layer (Mainnet/Testnet compatible)
* **Token Standard:** SIP-010 (Fungible Token)
* **Storage Model:** On-chain maps and vars with per-user segregation
* **Frontend (optional):** React / Next.js + Hiro Wallet Integration

---

## **Future Extensions**

* 🔗 Integration with **off-chain fitness oracles (HealthKit, Google Fit, Strava)**
* 🧭 **DAO Governance Module** for community parameter voting
* 🎮 **NFT-based Avatar Badges** tied to on-chain achievements
* 📊 **Analytics Dashboard** with leaderboard visualization

---

## **License**

MIT License © MoveRewards Contributors
Built for the Bitcoin economy with ❤️ and movement in mind.
