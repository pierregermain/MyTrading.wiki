# BB CON MA
```
// This Pine Script™ code is subject to the terms of the Mozilla Public License 2.0 at https://mozilla.org/MPL/2.0/
// © pwb2008

//@version=6
indicator(shorttitle="BB with slow MA", title="Bollinger Bands with 2 MA", overlay=true, timeframe="", timeframe_gaps=true)

// Parámetros de las Bandas de Bollinger
length = input.int(20, minval=1)
maType = input.string("SMA", "Basis MA Type", options = ["SMA", "EMA", "SMMA (RMA)", "WMA", "VWMA"])
src = input(close, title="Source")
mult = input.float(2.0, minval=0.001, maxval=50, title="StdDev")

// Función para calcular MA
ma(source, length, _type) =>
    switch _type
        "SMA" => ta.sma(source, length)
        "EMA" => ta.ema(source, length)
        "SMMA (RMA)" => ta.rma(source, length)
        "WMA" => ta.wma(source, length)
        "VWMA" => ta.vwma(source, length)

// Cálculo de las Bandas de Bollinger
basis = ma(src, length, maType)
dev = mult * ta.stdev(src, length)
upper = basis + dev
lower = basis - dev
offset = input.int(0, "Offset", minval = -500, maxval = 500, display = display.data_window)

// Plot de las Bandas de Bollinger
plot(basis, "Basis", color=color.new(#2962FF, 100-10), offset=offset)
p1 = plot(upper, "Upper", color=color.new(#00BCD4,100-20), offset=offset)
p2 = plot(lower, "Lower", color=color.new(#00BCD4,100-20), offset=offset)
fill(p1, p2, title="Background", color=color.rgb(33, 150, 243, 98))

// Parámetros de las Medias Móviles
fastPeriods = input.int(52, minval=1, title="Fast Periods")
medianPeriods = input.int(260, minval=1, title="Median Periods")
slowPeriods = input.int(468, minval=1, title="Slow Periods")


// Cálculo de EMAs
eFast = ta.ema(close, fastPeriods)
eMedian = ta.ema(close, medianPeriods)
eSlow = ta.ema(close, slowPeriods)


// Plot de las Medias Móviles
plot(eFast, color=color.new(#673AB7, 100-30), linewidth=2, title="EMA fast")  
plot(eMedian, color=color.new(#673AB7, 100-30), linewidth=2, title="EMA median") 
plot(eSlow, color=color.new(#673AB7, 100-30), linewidth=2, title="EMA slow") 
```





# Indicator MA 200
```
//
// @author PIERRE
//
study(title="Multi Indicators- MA 200",shorttitle="Multi Indicator Pierre", overlay=true)

slowPeriods = input(200, minval=1, title="Slow Periods")

sSlow = sma(close, slowPeriods)
eSlow = ema(close, slowPeriods)


plot(eSlow, color = blue, linewidth=2, title="Slow EMA")

//=========================================================================

```

# Multi indicators MA, EMA, MA CRoss, Parabolic Sar

```
//
// @author ghasrfakhri
//
study(title="Multi Indicators- MA, EMA, MA Cross, Parabolic Sar",shorttitle="Multi Indicator", overlay=true)

fastPeriods = input(20, minval=1, title="Fast Periods"),
midPeriods = input(50, minval=1, title="Medium Periods"),
slowPeriods = input(200, minval=1, title="Slow Periods")

sFast = sma(close, fastPeriods)
sMid = sma(close, midPeriods)
sSlow = sma(close, slowPeriods)

eFast = ema(close, fastPeriods)
eMid = ema(close, midPeriods)
eSlow = ema(close, slowPeriods)

start = input(0.02, title="SAR Start")
increment = input(0.02, title="SAR Increment")
maximum = input(0.2, title="SAR Maximum")

psar = sar(start, increment, maximum)
plot(psar, style = circles, linewidth = 1, title="SAR")


plot(sFast, color = red, linewidth=1, title="Fast SMA")
plot(eFast, color = red, linewidth=2, title="Fast EMA")

plot(sMid, color = orange, title="Medium SMA")
plot(eMid, color = orange, title="Medium EMA")

plot(sSlow, color = blue, linewidth=1, title="Slow SMA")
plot(eSlow, color = blue, linewidth=2, title="Slow EMA")


plot(cross(sFast, sSlow) ? sFast : na, style = cross, linewidth = 4, title="Fast-Slow Simple Cross")
plot(cross(eFast, eSlow) ? eFast : na, style = cross, linewidth = 4, title="Fast-Slow Exp Cross")

plot(cross(sMid, sSlow) ? sMid : na, style = cross, linewidth = 4, title="Mid-Slow Simple Cross")
plot(cross(eMid, eSlow) ? eMid : na, style = cross, linewidth = 4, title="Mid-Slow Exp Cross")

plot(cross(sMid, sFast) ? sFast : na, style = cross, linewidth = 4, title="Fast-Mid Simple Cross")
plot(cross(eMid, eFast) ? eFast : na, style = cross, linewidth = 4, title="Fast-Mid Exp Cross")
```