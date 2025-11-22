# AugmentBond

Tokenized derivatives enabling on-chain exposure to human augmentation and cybernetic enhancement technologies via oracle-fed innovation indices.

## Overview

AugmentBond is a Clarity smart contract deployed on the Stacks blockchain that implements derivative bonds tied to innovation indices for human augmentation technologies. The protocol enables users to gain exposure to emerging technologies in neural enhancement, bionic limbs, genetic modification, and sensory augmentation through oracle-fed price mechanisms.

## Features

- **Multi-Index Derivative Bonds**: Issue bonds tied to four distinct human augmentation technology indices
- **Oracle-Fed Price Updates**: Authorized oracles provide real-time index value updates
- **Automated Settlement**: Bonds mature after a defined period and can be settled with calculated payouts
- **Transferable Positions**: Bond ownership can be transferred between principals
- **Protocol Fee System**: Built-in fee mechanism with accumulated fee tracking
- **Staleness Protection**: Price staleness detection to ensure data freshness
- **Fungible Bond Tokens**: SIP-010 compliant fungible tokens representing bond positions

## Technical Specifications

### Blockchain Platform
- **Network**: Stacks
- **Language**: Clarity 3
- **Token Standard**: SIP-010 Fungible Token

### Bond Mechanics
- **Maturity Period**: 4,320 blocks (approximately 30 days at 10-minute block times)
- **Maximum Price Staleness**: 144 blocks (approximately 24 hours)
- **Protocol Fee**: 50 basis points (0.5%) - configurable up to 10%
- **Maximum Bonds per User**: 100

### Supported Innovation Indices

1. **Neural Enhancement Index** (`neural`)
   - Tracks innovations in brain-computer interfaces and cognitive augmentation

2. **Bionic Limb Index** (`bionic`)
   - Tracks developments in prosthetic and bionic limb technology

3. **Genetic Modification Index** (`genetic`)
   - Tracks progress in human genetic engineering technologies

4. **Sensory Augmentation Index** (`sensory`)
   - Tracks advancements in sensory enhancement technologies

All indices are denominated with a base value of 1,000,000 representing 100%.

## Installation

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) v1.0.0 or higher
- [Node.js](https://nodejs.org/) v16 or higher (for testing)
- [Git](https://git-scm.com/)

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd AugmentBond
```

2. Navigate to the contract directory:
```bash
cd AugmentBond_contract
```

3. Install dependencies:
```bash
npm install
```

4. Verify the contract:
```bash
clarinet check
```

5. Run tests (if available):
```bash
clarinet test
```

## Usage Examples

### For Bond Holders

#### Issue a New Bond

Create a derivative bond tied to a specific augmentation index:

```clarity
;; Issue a bond tied to the neural enhancement index
;; Collateral amount: 1,000,000 micro-STX (1 STX)
(contract-call? .AugmentBond issue-bond "neural" u1000000)

;; Returns: (ok bond-id)
;; Example: (ok u1)
```

#### Check Bond Details

Retrieve information about a specific bond:

```clarity
(contract-call? .AugmentBond get-bond-details u1)

;; Returns bond data including:
;; - owner: principal
;; - index-type: string
;; - collateral-amount: uint
;; - initial-index-value: uint
;; - issue-block: uint
;; - maturity-block: uint
;; - is-settled: bool
```

#### Calculate Current Bond Value

Estimate the current value of a bond before maturity:

```clarity
(contract-call? .AugmentBond calculate-bond-value u1)

;; Returns:
;; {
;;   current-value: uint,
;;   performance-ratio: uint,
;;   is-matured: bool
;; }
```

#### Settle a Matured Bond

Redeem a bond after it reaches maturity:

```clarity
(contract-call? .AugmentBond settle-bond u1)

;; Returns:
;; {
;;   payout: uint,
;;   fee: uint,
;;   performance: uint
;; }
```

#### Transfer Bond Ownership

Transfer a bond to another principal:

```clarity
(contract-call? .AugmentBond transfer-bond u1 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)

;; Returns: (ok true)
```

#### View Your Bonds

Get a list of all bond IDs owned by a user:

```clarity
(contract-call? .AugmentBond get-user-bonds tx-sender)

;; Returns:
;; (ok (some { bond-ids: (list u1 u2 u3) }))
```

### For Oracles

#### Update Innovation Indices

Authorized oracles can update index values:

```clarity
;; Update neural enhancement index
(contract-call? .AugmentBond update-neural-index u1050000)

;; Update bionic limb index
(contract-call? .AugmentBond update-bionic-index u980000)

;; Update genetic modification index
(contract-call? .AugmentBond update-genetic-index u1200000)

;; Update sensory augmentation index
(contract-call? .AugmentBond update-sensory-index u1100000)
```

#### Check All Current Indices

View all current index values and last update blocks:

```clarity
(contract-call? .AugmentBond get-all-indices)

;; Returns:
;; {
;;   neural: uint,
;;   bionic: uint,
;;   genetic: uint,
;;   sensory: uint,
;;   neural-last-update: uint,
;;   bionic-last-update: uint,
;;   genetic-last-update: uint,
;;   sensory-last-update: uint
;; }
```

### For Contract Owner

#### Authorize a New Oracle

Grant oracle permissions to a principal:

```clarity
(contract-call? .AugmentBond authorize-oracle 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)

;; Returns: (ok true)
```

#### Deauthorize an Oracle

Revoke oracle permissions:

```clarity
(contract-call? .AugmentBond deauthorize-oracle 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)

;; Returns: (ok true)
```

#### Update Protocol Fee

Modify the protocol fee (in basis points):

```clarity
;; Set fee to 1% (100 basis points)
(contract-call? .AugmentBond set-protocol-fee u100)

;; Returns: (ok true)
```

#### Withdraw Accumulated Fees

Extract accumulated protocol fees:

```clarity
(contract-call? .AugmentBond withdraw-fees tx-sender)

;; Returns: (ok fees-amount)
```

#### View Protocol Statistics

Get overall protocol metrics:

```clarity
(contract-call? .AugmentBond get-protocol-stats)

;; Returns:
;; {
;;   total-bonds-issued: uint,
;;   accumulated-fees: uint,
;;   protocol-fee-bps: uint,
;;   oracle: principal
;; }
```

## Contract Functions Documentation

### Public Functions

#### Bond Management

**`issue-bond`**
```clarity
(define-public (issue-bond (index-type (string-ascii 20)) (collateral-amount uint)))
```
Issues a new derivative bond tied to a specific augmentation index.

Parameters:
- `index-type`: The index to track ("neural", "bionic", "genetic", or "sensory")
- `collateral-amount`: Amount of collateral in micro-units

Returns: `(ok bond-id)` on success

**`settle-bond`**
```clarity
(define-public (settle-bond (bond-id uint)))
```
Settles a matured bond and calculates the payout based on index performance.

Parameters:
- `bond-id`: The unique identifier of the bond to settle

Returns: `(ok { payout: uint, fee: uint, performance: uint })`

**`transfer-bond`**
```clarity
(define-public (transfer-bond (bond-id uint) (new-owner principal)))
```
Transfers bond ownership to a new principal.

Parameters:
- `bond-id`: The bond to transfer
- `new-owner`: The recipient principal

Returns: `(ok true)` on success

#### Oracle Management

**`set-oracle`**
```clarity
(define-public (set-oracle (new-oracle principal)))
```
Sets the primary oracle address (owner only).

**`authorize-oracle`**
```clarity
(define-public (authorize-oracle (oracle principal)))
```
Adds a new authorized oracle (owner only).

**`deauthorize-oracle`**
```clarity
(define-public (deauthorize-oracle (oracle principal)))
```
Removes oracle authorization (owner only).

**`update-neural-index`**
```clarity
(define-public (update-neural-index (new-value uint)))
```
Updates the neural enhancement index value (oracle only).

**`update-bionic-index`**
```clarity
(define-public (update-bionic-index (new-value uint)))
```
Updates the bionic limb index value (oracle only).

**`update-genetic-index`**
```clarity
(define-public (update-genetic-index (new-value uint)))
```
Updates the genetic modification index value (oracle only).

**`update-sensory-index`**
```clarity
(define-public (update-sensory-index (new-value uint)))
```
Updates the sensory augmentation index value (oracle only).

#### Administrative Functions

**`withdraw-fees`**
```clarity
(define-public (withdraw-fees (recipient principal)))
```
Withdraws accumulated protocol fees (owner only).

**`set-protocol-fee`**
```clarity
(define-public (set-protocol-fee (new-fee-basis-points uint)))
```
Updates the protocol fee percentage (owner only). Maximum 10% (1000 basis points).

### Read-Only Functions

**`get-bond-details`**
```clarity
(define-read-only (get-bond-details (bond-id uint)))
```
Returns complete information about a specific bond.

**`get-user-bonds`**
```clarity
(define-read-only (get-user-bonds (user principal)))
```
Returns the list of bond IDs owned by a user.

**`get-current-index-value`**
```clarity
(define-read-only (get-current-index-value (index-type (string-ascii 20))))
```
Returns the current value of a specified index.

**`get-all-indices`**
```clarity
(define-read-only (get-all-indices))
```
Returns all index values and their last update blocks.

**`calculate-bond-value`**
```clarity
(define-read-only (calculate-bond-value (bond-id uint)))
```
Calculates the current estimated value of a bond.

**`get-protocol-stats`**
```clarity
(define-read-only (get-protocol-stats))
```
Returns overall protocol statistics.

**`is-authorized-oracle`**
```clarity
(define-read-only (is-authorized-oracle (oracle principal)))
```
Checks if a principal is an authorized oracle.

**`is-price-stale`**
```clarity
(define-read-only (is-price-stale (index-type (string-ascii 20))))
```
Checks if an index price is stale (older than 144 blocks).

**`get-balance`**
```clarity
(define-read-only (get-balance (account principal)))
```
Returns the bond token balance for an account.

**`get-total-supply`**
```clarity
(define-read-only (get-total-supply))
```
Returns the total supply of bond tokens.

## Deployment Guide

### Local Deployment (Devnet)

1. Start a local Clarinet console:
```bash
clarinet console
```

2. Deploy the contract:
```clarity
(contract-call? .AugmentBond set-oracle tx-sender)
```

3. Initialize index values (as oracle):
```clarity
(contract-call? .AugmentBond update-neural-index u1000000)
(contract-call? .AugmentBond update-bionic-index u1000000)
(contract-call? .AugmentBond update-genetic-index u1000000)
(contract-call? .AugmentBond update-sensory-index u1000000)
```

### Testnet Deployment

1. Configure your testnet settings in `settings/Testnet.toml`

2. Deploy using Clarinet:
```bash
clarinet deployments generate --testnet
clarinet deployments apply --testnet
```

3. Initialize the contract with oracle address:
```bash
clarinet run --testnet initialize-oracle.tx
```

### Mainnet Deployment

1. Audit the contract thoroughly

2. Configure mainnet settings in `settings/Mainnet.toml`

3. Generate deployment plan:
```bash
clarinet deployments generate --mainnet
```

4. Review the deployment plan carefully

5. Deploy to mainnet:
```bash
clarinet deployments apply --mainnet
```

6. Verify contract deployment on Stacks Explorer

7. Initialize oracle and set initial index values

## Security Notes

### Access Control

- **Contract Owner**: The deploying address has exclusive rights to:
  - Manage oracle authorizations
  - Modify protocol fees
  - Withdraw accumulated fees

- **Authorized Oracles**: Only authorized oracles can update index values

- **Bond Owners**: Only bond owners can settle or transfer their bonds

### Security Considerations

1. **Oracle Trust**: The protocol relies on authorized oracles for accurate index data. Ensure oracles are trustworthy and implement fail-safes.

2. **Price Staleness**: The contract includes staleness detection (144 blocks). Monitor oracle uptime to prevent stale data.

3. **Fee Limits**: Protocol fees are capped at 10% (1000 basis points) to prevent excessive extraction.

4. **Bond Limits**: Users can hold a maximum of 100 bonds to prevent data structure overflow.

5. **Irreversible Settlements**: Bond settlements are final and cannot be reversed. Ensure maturity before settling.

6. **Transfer Caution**: Bond transfers also transfer the underlying collateral tokens. Verify recipient addresses.

### Best Practices

- **Regular Oracle Updates**: Maintain index freshness by updating at least every 24 hours
- **Fee Monitoring**: Track accumulated fees and withdraw periodically
- **Index Validation**: Validate index values before updates to prevent extreme fluctuations
- **Multi-Oracle Setup**: Use multiple authorized oracles for redundancy
- **Audit Trail**: Monitor all bond issuances, settlements, and transfers

### Known Limitations

1. Users cannot cancel bonds before maturity
2. No partial bond settlements
3. Index values cannot be zero
4. Bond transfers require sufficient token balance
5. Maximum 100 bonds per user address

### Error Codes

- `u100`: Owner-only operation attempted by non-owner
- `u101`: Unauthorized operation
- `u102`: Invalid amount (zero or exceeds limits)
- `u103`: Insufficient balance
- `u104`: Bond not found
- `u105`: Bond already settled
- `u106`: Bond not yet matured
- `u107`: Invalid index type
- `u108`: Unauthorized oracle
- `u109`: Stale price data

## License

This project is provided as-is for educational and research purposes. Review and audit thoroughly before any production use.

## Contributing

Contributions are welcome. Please submit issues and pull requests for:
- Bug fixes
- Security improvements
- Documentation enhancements
- Test coverage expansion

## Disclaimer

This smart contract involves financial derivatives and should be thoroughly audited before mainnet deployment. Users should understand the risks associated with derivative instruments and oracle-dependent systems. This software is provided without warranty.
