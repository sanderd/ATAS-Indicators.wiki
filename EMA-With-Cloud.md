## Introduction

This indicator adds an Exponential Moving Average, together with a cloud based on standard deviation.

- EMA = EMA(`EMA Period`)
- Cloud Lower Border = `EMA Period` - STDDEV(`EMA Period` * `EMA Cloud Period Factor`) / `EMA Cloud Width Factor`
- Cloud Upper Border = `EMA Period` + STDDEV(`EMA Period` * `EMA Cloud Period Factor`) / `EMA Cloud Width Factor`

## Screenshot

![Screenshot](https://github.com/sanderd/ATAS-Indicators/blob/master/documentation/ema-with-cloud/indicator-screenshot.png)

![Indicator settings](https://github.com/sanderd/ATAS-Indicators/blob/master/documentation/ema-with-cloud/indicator-settings.png)
