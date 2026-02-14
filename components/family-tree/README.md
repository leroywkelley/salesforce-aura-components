# Contact Family Tree

Visual family hierarchy starting from the Head of Household. Displays a tree structure with expand/collapse functionality, connecting lines, and click-to-navigate.

## Features
- Root node = Head of Household (no duplicates)
- Recursive child contact traversal
- Displays Contact Name and Household Role
- Current contact highlighted with blue border and checkmark
- Click any node to navigate to that Contact record
- Expand/collapse branches
- Centered tree layout with connector lines

## Components
- **ContactFamilyTree** — Main wrapper, loads data
- **ContactFamilyTreeNode** — Recursive node renderer

## Files
| File | Description |
|------|-------------|
| `ContactFamilyTree.cmp` | Main tree container |
| `ContactFamilyTreeController.js` | Init and data loading |
| `ContactFamilyTree.css` | Tree layout styling |
| `ContactFamilyTreeNode.cmp` | Recursive node component |
| `ContactFamilyTreeNodeController.js` | Expand/collapse, navigation |
| `ContactFamilyTreeNode.css` | Node card and connector styling |
| `ContactFamilyTreeController.cls` | Apex — recursive family builder |
| `ContactFamilyTreeControllerTest.cls` | Test class |

## Object Requirements
- **Contact** (standard) — needs `Household_Role__c`, `AccountId` for household grouping, `ReportsToId` for hierarchy

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
