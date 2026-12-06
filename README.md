# Pocket Option Trading Bot

This repository contains Python scripts for Pocket Option trading automation and historical backtesting. Windows builds are available separately. The macOS and Linux scripts cover indicator-based trading, machine learning, and backtesting.

- [Windows builds and version comparison](#windows-builds)
- [Python setup for macOS and Linux](#python-setup-for-macos-and-linux)
- [Backtest on historical data](#backtest)

> **Risk warning:** Binary options involve a high risk of loss. You can lose the full amount staked. Automation can amplify losses, especially with Martingale strategies that increase stakes after losses. Backtests and demo results do not predict live performance. Evaluate the software on a demo account.

## Windows builds

| Version | Access | Download |
| --- | --- | --- |
| v1 | Free | [Download v1 for Windows](https://drive.google.com/file/d/1RiNGyNvrSooTqOWVv6vj9GKtWupOtfMs) |
| v2 | Paid, with a trial limited to 10 trades per day | [Download v2 for Windows](https://drive.google.com/file/d/1NnOpoKeE08Q-oMSzpQ-VZ2h4i7ZtHAVB) |

Choose a version, download its archive, and extract it using the password `Password`. Start with a demo account. For help with setup or v2 access, use [Telegram](https://t.me/pocketoption_trading_bot).

### What's in v2

v2 adds multiple assets, a visual strategy editor, configurable timeframes, minimum payout, take profit and stop loss settings, and built-in historical backtesting. It also supports reversing CALL and PUT and configuring Martingale stake amounts.

## Python setup for macOS and Linux

From the repository root, create a virtual environment and install the base dependencies. The indicator, machine-learning, and backtest scripts also use `stock-indicators`, which requires a [.NET runtime](https://dotnet.microsoft.com/download). The browser-based scripts require Chrome.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt stock-indicators
```

| Script | Purpose | Additional Python dependency |
| --- | --- | --- |
| [po_bot_indicators.py](po_bot_indicators.py) | Run an indicator-based bot | — |
| [po_bot_ml.py](po_bot_ml.py) | Run the Random Forest bot | `scikit-learn` |
| [test_on_historical_data.py](test_on_historical_data.py) | Evaluate a strategy on historical data | `yfinance` |

Install the additional dependency for your script with `python -m pip install`, followed by its package name. For the browser-based bots, use a demo account during setup and testing. Run the selected script with `python` from the repository root.

## Strategy details
Bot connects to websocket and receives signals every half a second from PO.
To make it more convenient, I simplify data to 1 second so that to use seconds
everywhere. After each change of currency, the screen reloads. It is to cut
unwanted signals from previous currencies.

### Pocket Option trading bot Martingale
`po_bot.py` - Martingale trading. The default strategy is pretty simple. If the previous candles are red, the bot makes 'put' order. And 'call' otherwise. You can see a current Martingale stack in the console (Martingale stack). For example, Martingale stack [1, 3, 7, 15, 31, 62, 124, 249, 499, 999] means that if you order $1 and lose, the next order will be $3, then $7, and so on. You can change `MARTINGALE_COEFFICIENT`.
!Important. Your timeframe always must be >= estimation. For example, if your timeframe is 10s, your estimation can't be 11s and higher.

### Pocket Option trading bot v2
`po_bot_v2.py` - the last version of the trading bot with all features.

### Pocket Option trading bot with indicators
`po_bot_indicators.py` - script allows you to try different indicators and their combinations. See how an example in `check_indicators()` works and make your updates. Currently, the PSAR strategy is used. Despite using default parameters `acceleration_step=0.02`, `max_acceleration_factor=0.2`, bot's sensitivity is higher, so additional orders appear. Works for 1m and higher timeframes.
Only for Mac, Linux, .NET6.0 or newer required: https://dotnet.microsoft.com/en-us/download/dotnet/6.0

### Pocket Option trading bot with machine learning
`po_bot_ml.py` - script makes orders based on prediction. Random Forest Classifier approach is used. The prediction is based on the indicators: `awesome_oscillator`, `PSAR`, `CCI` and `MACD` from the last 100 candles. Bot makes an order when the probability is > 0.60. You can set even higher values (0.70, 0.80, 0.90) in the `check_data()` method. !important! You have to set estimation = TIME param. For example, if your `po_bot_ml.py/TIME`=5, then set your estimation to 5 candles. Another example, your timeframe is 30m, and your estimation is 1h, so set TIME=2. The bot makes a prediction only for PUT action. And if probability < 30%, then CALL action fires. Works for 1m and higher timeframes.
Only for Mac, Linux, .NET6.0 or newer required: https://dotnet.microsoft.com/en-us/download/dotnet/6.0

## Backtest
`test_on_historical_data.py` - here you can backtest strategies on historical data of 1m and 5m timeframes. To create your own history files, set `SAVE_CSV` to `True` in `po_bot_indicators.py`. Or you can use any non-OTC assets available in yfinance to get history data.
You can also run a backtest in the v2 interface.

## FAQ

**Can the bot guarantee profits?**

There is no guaranteed return. A historical backtest shows how a strategy performed on the selected data. Losses are possible, and a series of losses can quickly increase the amount at risk when using Martingale.

## Support and links

- [Telegram support](https://t.me/pocketoption_trading_bot)
- [YouTube](https://www.youtube.com/channel/UCfVo7aRwQ0M0EV6LeC7R5Gw)
- [Pocket Option registration (affiliate link)](https://pocket2.click/register?utm_campaign=806509&utm_source=affiliate&utm_medium=sr&a=ovlztqbPkiBiOt&ac=github)
- [Support the author](https://buymeacoffee.com/vitaliisviatiuk)
