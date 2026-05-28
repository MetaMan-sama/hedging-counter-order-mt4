# Hedging Counter-Order Script — MQL4 Script

A MetaTrader 4 script that automates **counter-order hedge placement** for an existing open position on a configurable symbol — validating symbol availability via `CheckSymbol()`, locating the existing position ticket via `FindOpenPosition()`, dispatching an `OP_SELL` hedge order via `PlaceHedgeOrder()`, and optionally monitoring the hedge's profit via a `MonitorHedgeProfit()` polling loop that automatically closes the hedge via `CloseHedgePosition()` when `OrderProfit()` meets or exceeds `HedgeProfitThreshold`.

---

## Overview

A hedge position is a counter-order placed opposite to an existing open trade to neutralize further directional exposure while keeping the original position live. Rather than closing a losing trade and crystallizing a loss, a hedging approach locks the current net exposure by placing an equal-size opposing order — effectively freezing the loss while allowing both positions to be managed independently. This strategy is particularly useful during high-impact news events, when a trader wants to protect an open position from a binary outcome without closing it; or when holding a longer-term position through a period of anticipated short-term volatility. This script implements the complete hedging workflow in four sequential steps: symbol validation, existing position discovery, hedge order placement, and optional profit-threshold auto-close monitoring — providing a structured, auditable hedge execution process rather than a manual two-click operation.

> **Note on file naming:** This file is distributed as `Time-Based_Trading_001.mq4` but implements a Hedging Counter-Order script. The README documents the actual implemented logic.

---

## Features

- **`CheckSymbol()` availability gate** — `MarketInfo(HedgeSymbol, MODE_BID) <= 0` check aborts the script before any order activity if the symbol is unavailable in Market Watch
- **`FindOpenPosition()` ticket resolver** — iterates `OrdersTotal()` via `OrderSelect(i, SELECT_BY_POS, MODE_TRADES)`, returning the first ticket where `OrderSymbol() == HedgeSymbol`; returns `-1` if no open position found; aborts script with log on `-1`
- **`PlaceHedgeOrder()` counter-order dispatcher** — fetches `MarketInfo(symbol, MODE_ASK)` for the hedge entry price; dispatches `OrderSend(symbol, OP_SELL, LotSize, NormalizeDouble(price, digits), 3, 0, 0, "Hedge Order", 0, 0, clrRed)`; returns ticket or `-1` on failure
- **`MonitorHedgeProfit()` profit-threshold loop** — when `CloseHedgeOnProfit = true`: `Sleep(1000)` per iteration; `OrderSelect(ticket, SELECT_BY_TICKET)` checks `OrderCloseTime() > 0` for already-closed guard; `OrderProfit() >= HedgeProfitThreshold` triggers `CloseHedgePosition()`
- **`CloseHedgePosition()`** — `OrderClose(ticket, OrderLots(), MarketInfo(OrderSymbol(), MODE_BID), 3, clrGreen)` with full `GetLastError()` logging on failure; returns `true` on success
- Logs all events — symbol check, position found, hedge placed, profit readings, closure result — to the MT4 **Experts** tab

---

## How It Works

1. `CheckSymbol()` validates availability; aborts on failure
2. `FindOpenPosition()` locates existing position; aborts if none found
3. `PlaceHedgeOrder()` dispatches `OP_SELL` hedge; aborts on `-1` ticket
4. If `CloseHedgeOnProfit = true`: `MonitorHedgeProfit()` polls every second until `OrderProfit() >= HedgeProfitThreshold` → `CloseHedgePosition()`

---

## Input Parameters

| Parameter              | Type   | Default  | Description                                                            |
|------------------------|--------|----------|------------------------------------------------------------------------|
| `HedgeSymbol`          | string | `EURUSD` | Symbol on which to find the existing position and place the hedge      |
| `LotSize`              | double | `0.1`    | Lot size for the counter-order hedge position                          |
| `CloseHedgeOnProfit`   | bool   | `true`   | Automatically close the hedge when profit threshold is reached         |
| `HedgeProfitThreshold` | double | `1.0`    | Profit in account currency at which to automatically close the hedge   |

---

## Installation

1. Copy `Time-Based_Trading_001.mq4` to `MQL4/Scripts/` in your MT4 data folder
2. Compile in MetaEditor (F7)
3. Drag onto any chart from Navigator → Scripts
4. Configure inputs and click **OK**

> **Warning:** This script places a real counter-order. Always test on a **demo account** first. Ensure you have an existing open position on `HedgeSymbol` before running.

---

## Requirements

- MetaTrader 4 (`#property strict` compatible build)
- MQL4 compiler (MetaEditor)
- An existing open position on `HedgeSymbol`

---

## License

MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
