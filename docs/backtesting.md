
 //@version=6
strategy("RSI MA Oversold Overbought | RR 1:3",
     overlay=true,
     initial_capital=10000,
     default_qty_type=strategy.percent_of_equity,
     default_qty_value=10,
     pyramiding=0,
     process_orders_on_close=true)

// ===== INPUTS =====
rsiLength = input.int(14, "RSI Period")
maLength  = input.int(9, "RSI EMA Period")
oversold  = input.float(30, "Oversold Level")
overbought = input.float(70, "Overbought Level")
swingLen  = input.int(5, "Swing Lookback", minval=1)
rr        = input.float(3.0, "Risk Reward", minval=0.1)

// ===== RSI CALCULATION =====
rsiValue = ta.rsi(close, rsiLength)
rsiEMA   = ta.ema(rsiValue, maLength)

// ===== ENTRY CONDITIONS =====
buySignal = ta.crossover(rsiValue, rsiEMA) and
     rsiValue[1] < oversold

sellSignal = ta.crossunder(rsiValue, rsiEMA) and
     rsiValue[1] > overbought

// ===== SWING STOP LOSS =====
swingLow  = ta.lowest(low, swingLen)
swingHigh = ta.highest(high, swingLen)

// ===== LONG TRADE =====
if buySignal and strategy.position_size == 0
    sl = swingLow
    risk = close - sl
    if risk > syminfo.mintick
        tp = close + risk * rr
        strategy.entry("BUY", strategy.long)
        strategy.exit("BUY EXIT", "BUY", stop=sl, limit=tp)

// ===== SHORT TRADE =====
if sellSignal and strategy.position_size == 0
    sl = swingHigh
    risk = sl - close
    if risk > syminfo.mintick
        tp = close - risk * rr
        strategy.entry("SELL", strategy.short)
        strategy.exit("SELL EXIT", "SELL", stop=sl, limit=tp)

// ===== VISUAL SIGNALS =====
plotshape(buySignal, title="BUY Signal",
     style=shape.labelup, location=location.belowbar,
     color=color.green, text="BUY", textcolor=color.white)

plotshape(sellSignal, title="SELL Signal",
     style=shape.labeldown, location=location.abovebar,
     color=color.red, text="SELL", textcolor=color.white)

// ===== RSI DATA WINDOW =====
plot(rsiValue, "RSI", display=display.data_window)
plot(rsiEMA, "RSI EMA", display=display.data_window)
