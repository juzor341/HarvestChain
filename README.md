# HarvestChain

## Farm-to-Market Supply Network Smart Contract

HarvestChain is a decentralized agricultural cooperative management system built on the Stacks blockchain using Clarity smart contracts. It facilitates transparent, efficient farm-to-market supply chain operations with built-in quality control, insurance mechanisms, and reputation systems.

## Overview

HarvestChain creates a trustless ecosystem where farmers can:
- Trade produce directly with other farmers
- Sell to the cooperative at guaranteed buyback rates
- Plant, grow, and harvest crops with yield bonuses
- Store produce for future sale
- Build reputation through quality production
- Protect their crops with insurance coverage

The cooperative lead manages pricing, margins, quality inspections, and farmer certifications, ensuring fair market operations.

---

## Key Features

### **Core Trading System**
- **Peer-to-Peer Trading**: Farmers can offer produce at custom rates and buy from each other
- **Cooperative Buyback**: Guaranteed purchase by cooperative at predetermined rates
- **Dynamic Pricing**: Flexible price adjustments based on market conditions
- **Supply Management**: Warehouse capacity controls with automatic supply tracking

### **Reputation & Certification**
- **Farmer Reputation**: Build trust through successful transactions and quality produce
- **Organic Certification**: Special certification status with financial incentives
- **Quality Scoring**: Inspection system rates produce quality (0-100 scale)

### **Production Cycle**
- **Planting System**: Allocate inventory to field cultivation
- **Harvest Bonuses**: Time-based yield bonuses reward patient farming
- **Storage Facilities**: Time-locked produce storage for price optimization

### **Risk Management (NEW)**
- **Crop Insurance**: Farmers can purchase coverage for their crops
- **Claims Processing**: Emergency claim system for crop losses (80% coverage)
- **Premium Pool**: Insurance premiums fund the cooperative's emergency reserves

### **Quality Control (NEW)**
- **Inspection System**: Cooperative lead rates produce quality
- **Reputation Impact**: Quality scores affect farmer reputation
- **Threshold Standards**: Configurable minimum quality requirements

---

## Architecture

### Data Variables
| Variable | Default | Description |
|----------|---------|-------------|
| `crop-price` | 100 | Base price per bushel |
| `farmer-quota` | 10,000 | Maximum quota per farmer |
| `coop-margin` | 5% | Cooperative's transaction fee |
| `buyback-rate` | 90% | Percentage of crop price for buybacks |
| `supply-cap` | 1,000,000 | Maximum warehouse capacity |
| `yield-bonus` | 10% | Time-based harvest bonus multiplier |
| `cert-incentive` | 50 | Bonus payment for certification |
| `quality-threshold` | 75 | Minimum quality score for reputation boost |

### Data Maps
- **farmer-stock**: Current produce inventory per farmer
- **farmer-revenue**: Financial balance per farmer
- **produce-offers**: Active sell offers with pricing
- **field-work**: Planted crops and planting timestamp
- **certified-farmers**: Organic certification status
- **farmer-reputation**: Reputation scores
- **stored-produce**: Time-locked storage holdings
- **produce-quality**: Quality inspection scores (NEW)
- **farmer-insurance**: Insurance coverage details (NEW)

---

## Function Reference

### Administrative Functions (Cooperative Lead Only)

#### `set-crop-price`
```clarity
(set-crop-price (price uint))
```
Sets the base market price per bushel.

#### `set-coop-margin`
```clarity
(set-coop-margin (margin uint))
```
Adjusts the cooperative's transaction fee (0-100%).

#### `set-buyback-rate`
```clarity
(set-buyback-rate (rate uint))
```
Sets the guaranteed buyback percentage (0-100%).

#### `set-supply-cap`
```clarity
(set-supply-cap (cap uint))
```
Updates maximum warehouse capacity.

#### `certify-farmer`
```clarity
(certify-farmer (farmer principal))
```
Grants organic certification to a farmer (+100 reputation, bonus payment).

#### `inspect-quality` ⭐ NEW
```clarity
(inspect-quality (farmer principal) (quality-score uint))
```
Rates a farmer's produce quality (0-100). Scores above threshold increase reputation by 10; below threshold decrease by 5.

#### `set-quality-threshold`
```clarity
(set-quality-threshold (threshold uint))
```
Sets the minimum quality score required for reputation bonuses.

---

### Farmer Functions

#### Trading & Sales

**`offer-produce`**
```clarity
(offer-produce (bushels uint) (rate uint))
```
List produce for sale at a custom price per bushel.

**`withdraw-offer`**
```clarity
(withdraw-offer (bushels uint))
```
Remove produce from market listings.

**`buy-produce`**
```clarity
(buy-produce (farmer principal) (bushels uint))
```
Purchase produce from another farmer (includes cooperative margin).

**`sell-to-coop`**
```clarity
(sell-to-coop (bushels uint))
```
Sell directly to cooperative at guaranteed buyback rate.

#### Production

**`plant-crops`**
```clarity
(plant-crops (bushels uint))
```
Allocate inventory to field planting (removes from stock).

**`harvest-crops`**
```clarity
(harvest-crops (bushels uint))
```
Harvest planted crops with time-based yield bonus.

**`store-produce`**
```clarity
(store-produce (bushels uint) (days uint))
```
Store produce in time-locked storage (specify release time in blocks).

**`retrieve-stored`**
```clarity
(retrieve-stored)
```
Withdraw produce after storage period expires.

**`distribute-produce`**
```clarity
(distribute-produce (recipients (list 10 {farmer: principal, bushels: uint})))
```
Distribute produce to multiple recipients in one transaction.

#### Risk Management (NEW)

**`purchase-insurance`** ⭐ NEW
```clarity
(purchase-insurance (coverage uint))
```
Buy crop insurance. Premium is 10% of coverage amount, paid to cooperative.

**`file-claim`** ⭐ NEW
```clarity
(file-claim (loss-amount uint))
```
File insurance claim for crop losses. Receives 80% payout, removes insurance coverage.

---

### Read-Only Functions

```clarity
(get-crop-price)
(get-coop-margin)
(get-buyback-rate)
(get-farmer-stock (farmer principal))
(get-farmer-revenue (farmer principal))
(get-produce-offer (farmer principal))
(get-market-supply)
(get-supply-cap)
(get-field-work (farmer principal))
(get-stored-produce (farmer principal))
(get-farmer-reputation (farmer principal))
(is-certified (farmer principal))
(get-produce-quality (farmer principal)) ⭐ NEW
(get-farmer-insurance (farmer principal)) ⭐ NEW
(get-quality-threshold) ⭐ NEW
```

---

## Getting Started

### Prerequisites
- Stacks wallet with STX tokens
- Clarity CLI or web-based contract deployment tool
- Basic understanding of blockchain transactions

### Deployment
1. Deploy the contract to Stacks blockchain
2. Contract deployer becomes `cooperative-lead`
3. Initialize market parameters using admin functions
4. Onboard farmers and begin operations

### Example Workflow

```clarity
;; 1. Admin sets market parameters
(contract-call? .harvestchain set-crop-price u150)
(contract-call? .harvestchain set-coop-margin u7)

;; 2. Farmer plants crops
(contract-call? .harvestchain plant-crops u500)

;; 3. After growth period, harvest with bonus
(contract-call? .harvestchain harvest-crops u500)

;; 4. Purchase insurance for protection
(contract-call? .harvestchain purchase-insurance u5000)

;; 5. Offer produce for sale
(contract-call? .harvestchain offer-produce u300 u120)

;; 6. Admin inspects quality
(contract-call? .harvestchain inspect-quality 'SP123... u85)

;; 7. Another farmer purchases
(contract-call? .harvestchain buy-produce 'SP123... u100)

;; 8. Or file claim if crops fail
(contract-call? .harvestchain file-claim u3000)
```

---

## Use Cases

### 🌍 **Smallholder Cooperatives**
Rural farming communities can create transparent, democratic marketplaces without intermediaries.

### 🏪 **Direct Farm-to-Consumer**
Consumers can trace produce origin, quality scores, and farmer reputation.

### 📊 **Agricultural Finance**
Insurance mechanisms provide financial safety nets for weather-dependent farming.

### 🎓 **Organic Certification**
Transparent certification tracking builds consumer trust in organic claims.

### 📈 **Yield Optimization**
Time-based bonuses incentivize optimal harvest timing and crop quality.

---

## Error Codes

| Code | Name | Description |
|------|------|-------------|
| u100 | `unauthorized` | Action requires cooperative lead privileges |
| u101 | `produce-shortage` | Insufficient inventory for operation |
| u102 | `deal-failed` | Transaction failed validation |
| u103 | `pricing-invalid` | Price must be greater than zero |
| u104 | `quantity-invalid` | Invalid quantity specified |
| u105 | `margin-error` | Margin percentage exceeds 100% |
| u106 | `buyback-failed` | Cooperative lacks funds for buyback |
| u107 | `duplicate-farmer` | Cannot trade with yourself |
| u108 | `warehouse-full` | Supply exceeds warehouse capacity |
| u109 | `capacity-issue` | New cap below current supply |
| u110 | `harvest-pending` | Storage period not yet elapsed |
| u111 | `certification-missing` | Operation requires certification |
| u112 | `already-certified` | Farmer already certified |
| u113 | `subsidy-failed` | Insufficient cooperative funds |
| u114 | `transfer-failed` | Transfer operation failed |
| u115 | `invalid-quality` | Quality score must be 0-100 |
| u116 | `inspection-failed` | Quality inspection failed |

---

## Security Considerations

- All transactions are atomic and validated before execution
- Stock levels verified before transfers
- Time-locks prevent premature storage withdrawal
- Insurance claims limited to coverage amount
- Only cooperative lead can modify system parameters
- Reputation system prevents gaming through quality checks

---

## Roadmap

- [ ] Multi-crop type support
- [ ] Weather oracle integration for automated claims
- [ ] DAO governance for cooperative decisions
- [ ] Token rewards for high-reputation farmers
- [ ] Cross-cooperative trading networks
- [ ] Mobile app integration
- [ ] Real-time market analytics dashboard

---

## Contributing

Contributions are welcome! Please submit pull requests or open issues for:
- Bug fixes
- Feature enhancements
- Documentation improvements
- Test coverage expansion