# 📈 Trend Reverser & Identifier (Pips Capture)

A TradingView Pine Script v6 indicator designed to help traders identify market trends using multiple Exponential Moving Averages (EMA) with optional smoothing methods and Bollinger Bands.

---

## ✨ Features

- 📊 **50 EMA Trend Detection**
  - Automatically changes color based on price position.
  - 🟢 Green = Bullish Trend
  - 🔴 Red = Bearish Trend

- 📈 **200 EMA**
  - Acts as a long-term trend filter.
  - Useful for identifying the overall market direction.

- ⚙️ **Optional EMA Smoothing**
  - SMA
  - EMA
  - SMMA (RMA)
  - WMA
  - VWMA

- 📉 **Optional Bollinger Bands**
  - Built on the smoothed EMA.
  - Adjustable Standard Deviation.
  - Dynamic volatility visualization.

- 🎨 Clean chart visualization.

- ⚡ Built using Pine Script Version 6.

---

## Indicators Included

### 1. 50 EMA (Trend Identifier)

The script plots a 50-period EMA.

Color Logic:

| Condition | Color |
|----------|-------|
| EMA > High | 🔴 Red |
| EMA < High | 🟢 Green |

This provides a quick visual representation of the current trend.

---

### 2. 200 EMA

A long-term EMA that helps traders identify the primary market trend.

Default Length:

```
200
```

Source:

```
Close Price
```

---

### 3. EMA Smoothing

You can optionally smooth the 200 EMA using different moving average types.

Available options:

- None
- SMA
- SMA + Bollinger Bands
- EMA
- SMMA (RMA)
- WMA
- VWMA

---

### 4. Bollinger Bands

When selecting:

```
SMA + Bollinger Bands
```

the script automatically plots:

- Upper Band
- Lower Band
- Filled Background

The Bollinger Bands are calculated using the smoothed EMA.

---

## Inputs

| Setting | Description |
|----------|-------------|
| EMA Length | Default 200 |
| Source | Close Price |
| Offset | Plot Offset |
| MA Type | Optional smoothing method |
| MA Length | Length of smoothing MA |
| BB StdDev | Bollinger Band multiplier |

---

## How to Use

### Bullish Trend

- Price above 50 EMA
- 50 EMA turns Green
- Price above 200 EMA

Potential bias:
> Buy opportunities

---

### Bearish Trend

- Price below 50 EMA
- 50 EMA turns Red
- Price below 200 EMA

Potential bias:
> Sell opportunities

---

## Strategy Idea

Example:

- Use the 200 EMA as the trend filter.
- Wait for price to respect the 50 EMA.
- Enter in the direction of the higher timeframe trend.
- Confirm entries with price action.

---

## Pine Script Version

```
@version=6
```

---

## Installation

1. Open TradingView.
2. Go to **Pine Editor**.
3. Paste the script.
4. Click **Add to Chart**.
5. Customize the settings according to your trading style.

---

## Screenshot

> Add your TradingView chart screenshot here.

Example:

```
images/chart.png
```

---

## Future Improvements

- Buy/Sell Signals
- Alerts
- Multi-Timeframe Confirmation
- Support & Resistance
- Trend Strength Meter
- Dashboard
- Volume Confirmation

---

## Disclaimer

This indicator is intended for educational and informational purposes only.

Trading involves significant financial risk. Always perform your own analysis before making trading decisions.

---

## Author

**uxG**

Made with ❤️ using Pine Script v6.