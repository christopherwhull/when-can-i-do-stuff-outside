# 🌤 When Can I Do Stuff Outside?

A single-page weather app that answers the one question you actually care about: **when will it be comfortable enough to go outside?**

**[→ Open the app](https://christopherwhull.github.io/when-can-i-do-stuff-outside/)**

---

## What it does

Most weather apps show you data. This one makes a decision for you.

It fetches a 10-day hourly forecast for your location and scans every hour to find the first window where *all* of your comfort thresholds are met at once — humidity, temperature, wind, and no rain. It then keeps re-checking every 15 minutes and updates automatically until conditions are right.

## Comfort thresholds (all adjustable)

| Slider | What it checks | Default |
|--------|---------------|---------|
| **RH ≤** | Relative humidity — above ~65% feels like a fog bank | 65% |
| **Temp ≥** | Feels-like temperature in °F | 50°F |
| **Wind ≤** | Wind speed in mph | 20 mph |
| **Daylight only** | Filters to hours between local sunrise and sunset | off |

Slide any threshold and the forecast updates instantly — no refetch needed.

## Forecast display

Each hour shows:

- 🌡 **RH%** — colored green → yellow → red by humidity level
- 🌧 **Rain %** — chance of precipitation in blue
- 🌡 **Feels-like temp** in °F
- 💨 **Wind speed + compass direction** in purple
- Hour cards highlighted green (dry), amber (damp), or blue-outlined (now)

Hours that meet all your thresholds are highlighted green. The headline tells you exactly when the next comfortable window starts — or, if nothing qualifies in 10 days, which threshold is blocking the best hour.

## How it works

- **Location**: auto-detected via [ipinfo.io](https://ipinfo.io), editable anytime
- **Forecast data**: [Open-Meteo](https://open-meteo.com/) — free, no API key required
- **Polling**: re-fetches every 15 minutes; stops automatically once it's comfortable out
- **No backend**: pure HTML/JS, runs entirely in the browser

## Running locally

No build step needed — just open `index.html` in any modern browser.

```
git clone https://github.com/christopherwhull/when-can-i-do-stuff-outside.git
cd when-can-i-do-stuff-outside
open index.html
```

## License

MIT
