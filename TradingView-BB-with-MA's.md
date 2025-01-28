```
// This Pine Script™ code is subject to the terms of the Mozilla Public License 2.0 at https://mozilla.org/MPL/2.0/
// © pwb2008

//@version=6
indicator(shorttitle="BB with slow MA", title="Bollinger Bands with 2 MA", overlay=true, timeframe="", timeframe_gaps=true)

// ----- Bollinger Bands -----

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
pl1 = plot(upper, "Upper", color=color.new(#00BCD4,100-20), offset=offset)
pl2 = plot(lower, "Lower", color=color.new(#00BCD4,100-20), offset=offset)
fill(pl1, pl2, title="Background", color=color.rgb(33, 150, 243, 98))

// ----------------- EMAs ------------------

// Parámetros de las Medias Móviles
p0 = input.int(26, minval=1, title="Semester 26")
p1 = input.int(52, minval=1, title="Anual 52")
p2 = input.int(104, minval=1, title="Bianual 104")
p3 = input.int(156, minval=1, title="Trienal 156")
p4 = input.int(208, minval=1, title="Cuatrienal 208")
p5 = input.int(260, minval=1, title="Quinquenal 260")
p6 = input.int(312, minval=1, title="Sextenial 312")
p8 = input.int(416, minval=1, title="Octorrenial 416")
p10 = input.int(520, minval=1, title="Decenal 520")


// Cálculo de EMAs
e0 = ta.ema(close, p0)
e1 = ta.ema(close, p1)
e2 = ta.ema(close, p2)
e3 = ta.ema(close, p3)
e4 = ta.ema(close, p4)
e5 = ta.ema(close, p5)
e6 = ta.ema(close, p6)
e8 = ta.ema(close, p8)
e10 = ta.ema(close, p10)


// Plot de las Medias Móviles
plot(e0, color=color.new(#e4b3c3e6, 10), linewidth=1, title="Semester")  
plot(e1, color=color.new(#e4b3c3e6, 10), linewidth=1, title="Anual")  
plot(e2, color=color.new(#e4b3c3e6, 10), linewidth=1, title="Bianual") 
plot(e3, color=color.new(#673AB7, 10), linewidth=1, title="Trienal")  
plot(e4, color=color.new(#673AB7, 10), linewidth=1, title="Cuatrienal") 
plot(e5, color=color.new(#673AB7, 10), linewidth=1, title="Quinquenal")  
plot(e6, color=color.new(#FF9800, 10), linewidth=1, title="Sextenial") 
plot(e8, color=color.new(#FF9800, 10), linewidth=1, title="Octorrenial") 
plot(e10, color=color.new(#FF9800, 10), linewidth=1, title="Decenal") 
```