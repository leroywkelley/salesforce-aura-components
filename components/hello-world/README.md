# Hello World

Starter Aura component that accepts a configurable text string and displays it. Great for learning Aura basics or as a component template.

## Design Attributes
| Attribute | Type | Default |
|-----------|------|---------|
| `inputText` | String | "Hello World!" |

## Files
| File | Description |
|------|-------------|
| `HelloWorld.cmp` | Component markup |
| `HelloWorld.cmp-meta.xml` | Metadata |
| `HelloWorld.design` | App Builder configuration |

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
