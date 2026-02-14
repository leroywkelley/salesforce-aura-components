# Loyalty Card

Displays a single visual loyalty card based on the member's tier. Supports Bronze, Silver, Gold, Platinum, and Diamond levels with distinct card designs.

## Features
- 5 loyalty tier designs with unique colors and styling
- Accepts loyalty level, guest name, and account number as parameters
- Dynamic card class and border color based on tier
- Property name branding
- No Apex required — pure client-side rendering

## Design Attributes
| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `loyaltyLevel` | String | Bronze | Tier: Bronze, Silver, Gold, Platinum, Diamond |
| `guestName` | String | Guest Name | Member's display name |
| `accountNumber` | String | 0000 0000 | Loyalty account number |
| `propertyName` | String | The Grand Meridian | Resort/property name |

## Files
| File | Description |
|------|-------------|
| `LoyaltyCard.cmp` | Card markup with tier-based styling |
| `LoyaltyCardController.js` | Tier class computation |
| `LoyaltyCard.css` | 5 card designs with gradients |
| `LoyaltyCard.design` | Experience Builder config |

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
