# Weather Forecast (OpenWeather API)

Displays today's weather forecast using the OpenWeather API. Accepts zip code and API key as parameters from a Salesforce Flow.

## Flow Input Parameters
| Parameter | Type | Description |
|-----------|------|-------------|
| `zipCode` | String | Zip code for weather lookup |
| `apiKey` | String | OpenWeather API key |

## Features
- Current temperature, conditions, and icon
- Wind speed and humidity
- Today's high/low
- Error handling for invalid zip codes

## Files
| File | Description |
|------|-------------|
| `OpenWeatherForecast.cmp` | Weather display card |
| `OpenWeatherForecastController.js` | Init and data binding |
| `OpenWeatherForecastHelper.js` | Server call handling |
| `OpenWeatherForecast.css` | Weather card styling |
| `OpenWeatherController.cls` | Apex — HTTP callout to OpenWeather API |
| `OpenWeatherControllerTest.cls` | Test class with mock callout |

## Setup Required
- OpenWeather API key (free tier works)
- Remote Site Setting for `https://api.openweathermap.org`

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
