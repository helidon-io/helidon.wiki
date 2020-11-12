Micrometer [1] is
>  a simple facade over the instrumentation clients for the most popular monitoring systems

with the aim of insulating application developers from particular metrics implementations and their APIs.

There are some terminology differences with Helidon metrics (inspired by MicroProfile metrics) but the key concepts are consistent. Notably, the term _meter_ refers to what MP refers to as a _metric_: the prescription to collect data of a given type (counter, timing, etc.) from a given point in the app. In Micrometer, a _metric_ is a single data observation of a meter.

## Similarities

Micrometer meter types (equiv MP metric)

* Timer (Timer)
* Counter (Counter)
* Gauge (Gauge)
* DistributionSummary (Histogram)
* LongTaskTimer
* FunctionCounter
* FunctionTimer
* TimeGauge

## Differences

The Micrometer API exposes some features that MP metrics (and therefore Helidon's implementation) does not currently include:

* composite registries - allows an app to publish to multiple metrics implementations at once without having to write the app code to do so explicitly
* filters - provide app-specific logic to:
    * accept or refuse registration of meters, 
    * transform the meter identification, and 
    * set up for certain types of meters what distribution calculations to perform (histograms, percentiles, etc.).


[1]  https://micrometer.io/docs/concepts 