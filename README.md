# Pocket Option Trading Bot

Choose the [Windows app](https://policensor.com/pocket-option-bot/?utm_source=github&utm_medium=referral&utm_campaign=pocket_option_bot&utm_content=readme_intro#downloads) to choose from six strategies and add RSI and Supertrend filters in v2.18, or use the Python scripts below to inspect indicators and test strategies on historical candles. Start with the backtest if you want to explore the code without connecting a trading account.

- [Windows builds and version comparison](#windows-builds)
- [Python setup for macOS and Linux](#python-setup-for-macos-and-linux)
- [Backtest on historical data](#backtest)

> **Risk warning:** Binary options involve a high risk of loss. You can lose the full amount staked. Automation can amplify losses, especially with Martingale strategies that increase stakes after losses. Backtests and demo results do not predict live performance. Evaluate the software on a demo account.

## Windows builds

| Version | Access | Windows |
| --- | --- | --- |
| v1 | Free | [v1 download and setup](https://policensor.com/pocket-option-bot/?utm_source=github&utm_medium=referral&utm_campaign=pocket_option_bot&utm_content=readme_v1#downloads) |
| v2 | $30 for 30 days · Trial limited to 10 trades per day | [v2 download and setup](https://policensor.com/pocket-option-bot/?utm_source=github&utm_medium=referral&utm_campaign=pocket_option_bot&utm_content=readme_v2#downloads) |

Choose a version, download its archive, and extract it using the password `Password`. Start with a demo account. For help with setup or v2 access, use [Telegram](https://t.me/pocketoption_trading_bot).

### Windows v2.18 strategies and filters

![Pocket Option Trading Bot v2.18 showing the six strategy choices, filters and backtest controls](https://policensor.com/static/pocket-option-bot/bot-v218-sharp.png)

Choose one base strategy in the **Strategies** panel. The screenshot shows a moving average crossover with SMA periods of 17 and 46. Those values illustrate one configuration.

| Strategy | What you can configure or inspect |
| --- | --- |
| Moving Averages Crossing | Select SMA, EMA or WMA independently for the fast and slow averages and set their periods. |
| Parabolic SAR (PSAR) | Use the Parabolic SAR strategy instead of a moving average crossover. |
| Vortex | Set the Vortex period. |
| Marubozu | Set the candle body percentage threshold. |
| Commodity Channel Index (CCI) | Set the CCI period. |
| Bollinger Bands | Set the band calculation period. |

**RSI** and **Supertrend** are optional filters applied after the base strategy produces a signal. RSI has separate CALL and PUT conditions. Supertrend has its own period. Martingale controls stake sizing separately.

The standalone [indicator example](po_bot_indicators.py) uses two simple moving averages. See [the v2 desktop source](po_bot_v2.py) for all six strategies and the filter logic.

The Windows app also supports historical backtesting, a minimum payout, take-profit and stop-loss limits, and reversing CALL and PUT.

[View the v2 interface](https://policensor.com/pocket-option-bot/?utm_source=github&utm_medium=referral&utm_campaign=pocket_option_bot&utm_content=readme_preview) · [Watch the v2.17 walkthrough](https://www.youtube.com/watch?v=8lvSxm1nAu0)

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

## How the Python scripts work

The browser scripts read market data from Chrome, build candles, and evaluate a rule or a model. They can place orders on the selected account. Check the account mode before running any browser script. The historical test runs separately.

| File | What to inspect |
| --- | --- |
| [po_bot_indicators.py](po_bot_indicators.py) | `check_indicators()` compares 3- and 8-candle simple moving averages and checks the direction of the last three values. |
| [po_bot_ml.py](po_bot_ml.py) | Random Forest classifier. `TIME` sets the prediction horizon in candle steps. A model score does not establish profitability. |
| [po_bot.py](po_bot.py) | Martingale example. Increasing the stake after losses can rapidly exhaust the balance. |
| [po_bot_v2.py](po_bot_v2.py) | Desktop interface source using Tkinter. See the Windows section for packaged builds. |

## Backtest

From the repository root, after the Python setup above, run this example using the included one-minute CSV. It reads one file and prints the counts without starting Chrome or placing trades.

```sh
python -m pip install yfinance
python - <<'PYTHON'
import test_on_historical_data as test

test.TIMEFRAME = 1
quotes = test.get_quotes("AUDCAD_2024_2_5_11.csv")
orders, wins, draws, losses = test.check_indicators(quotes)
print(f"Candles {len(quotes)} | Orders {orders} | Wins {wins} | Draws {draws} | Losses {losses}")
PYTHON
```

Running `python test_on_historical_data.py` directly uses the network. Its default example requests one-minute AUDUSD=X candles from yfinance. The CSV loop in `main()` is commented out.

| Setting | Scope | Meaning |
| --- | --- | --- |
| `TIMEFRAME` | CSV reader | Selects [data_1m](data_1m) or [data_5m](data_5m) with 1 or 5. The yfinance interval is set separately. |
| `EXPIRATION` | Historical test | Number of candles to the outcome check. |
| `SAVE_CSV` | Indicator script | Controls saving candle data. |

A win count alone cannot tell you the monetary result. Payouts, stakes and execution conditions matter. Record the file, interval, settings and code revision before comparing runs.

## Troubleshooting

- **Missing Python package** — activate the virtual environment and run `python -m pip --version` to check the installation path. Install the extra listed for the selected script.
- **Runtime initialization fails** — check `dotnet --list-runtimes` if the .NET CLI is installed. Check that the runtime architecture matches Python.
- **CSV file missing** — run from the repository root, confirm the filename and check the selected timeframe.
- **Zero orders** — inspect candle count and data coverage. The script's summary divides by the order count, so an empty run may raise `ZeroDivisionError`. The example above prints raw counts.

## FAQ

**Do I need a trading account for the CSV example?**

No. It reads the bundled sample locally. The script still imports yfinance, so install that dependency first.

**Why do my CSV results differ from the default run?**

The sample uses AUDCAD. The default run downloads AUDUSD=X for a different date range. Compare the same asset, dates and candle interval.

**Can I use five-minute candles?**

For local files, select `TIMEFRAME = 5` and choose a file from `data_5m`. This does not resample the one-minute files.

**What is the difference between the v2 trial and a license?**

The trial is limited to 10 trades per day. The Windows page lists the current price and download options.

**Where can I review the code before running it?**

Use the file links above. A source listing alone does not verify the contents of a downloaded executable. Never send passwords or session cookies to support.

**Can the bot guarantee profits?**

There is no guaranteed return. A historical backtest shows how a strategy performed on the selected data. Losses are possible, and a series of losses can quickly increase the amount at risk when using Martingale.

## Support and links

- [Telegram support](https://t.me/pocketoption_trading_bot)
- [YouTube](https://www.youtube.com/channel/UCfVo7aRwQ0M0EV6LeC7R5Gw)
- [Pocket Option registration (affiliate link)](https://pocket2.click/register?utm_campaign=806509&utm_source=affiliate&utm_medium=sr&a=ovlztqbPkiBiOt&ac=github)
- [Support the author](https://buymeacoffee.com/vitaliisviatiuk)
