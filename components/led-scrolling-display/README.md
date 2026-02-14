# LED Scrolling Display

Casino-style LED ticker display with scrolling text. Fully configurable colors, speed, font size, and display height via design attributes.

## Design Attributes
| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `message` | String | "LED SCROLLING DISPLAY" | Scrolling text |
| `textColor` | String | #00FF00 | LED text color |
| `scrollSpeed` | Integer | 20 | Scroll cycle duration (seconds) |
| `backgroundColor` | String | #000000 | Background color |
| `fontSize` | Integer | 32 | Text size (px) |
| `displayHeight` | Integer | 60 | Display height (px) |

## Files
| File | Description |
|------|-------------|
| `LEDScrollingDisplay.cmp` | Component with CSS animation |
| `LEDScrollingDisplayController.js` | Style computation |
| `LEDScrollingDisplay.css` | Keyframe animation and LED styling |
| `LEDScrollingDisplay.design` | Experience Builder config |

## No Apex required — pure client-side component.

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
