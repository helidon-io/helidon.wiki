# Intro
## What is Micrometer
Micrometer [1] is
>  a simple facade over the instrumentation clients for the most popular monitoring systems

with the aim of insulating application developers from particular metrics implementations and their APIs.

## Micrometer elsewhere

Recent discussions on the MicroProfile mailing list suggest that in an upcoming major release (likely MP Metrics 4.0), MP will adopt Micrometer as the (preferred) API. There has been conversation about perhaps dropping JSON output support. In the Micrometer world, different output formats take the form of different `MeterRegistry` instances which is a bit different from the MP approach and our implementation in which the knowledge of how to format a metric is embedded in each metric's implementation class.

Quarkus supports MP and Micrometer but prefers the Micrometer API, and it provides a Quarkus extension which maps the MP metrics API to Micrometer.

# Micrometer and Helidon metrics

## Proposed plan
1. Short-term: provide optional Helidon metrics modules (one for SE, one for MP) which implement the Micrometer API and annotations. Developers could write their apps to depend on the SE or MP Helidon Micrometer module instead of the original Helidon metrics SE or MP one. Such developers would use Maven `exclude` for the older module and declare a dependency on the Micrometer one. Internally, at first the new Helidon Micrometer module would essentially serve as an adapter from the Micrometer API to the existing Helidon metrics implementation.
2. Medium-term:
    1. rewrite the Helidon Micrometer modules so they were the main implementation, and
    1. rewrite the original Helidon metrics modules so they were adapters to the new Micrometer-based implementations.
We would maintain backward compatibility through the short- and medium-term steps.
3. Longer-term: At a major Helidon release that is synchronized with the major release of MP which changes to the Micrometer API, change our bundles to include the Micrometer implementations instead of the original MP-based ones.

### Terminology
There are some terminology differences with Helidon metrics (inspired by MicroProfile metrics). 

In Micrometer, a _registry_ denotes different ways of formatting metrics for output. For example, there'd be one for Prometheus and one for OpenTelemetry. In Helidon, a registry contains a given category of metrics and there are three built-in ones: base, vendor, and application.

Notably, the term _meter_ refers to what MP refers to as a _metric_: the prescription to collect data of a given type (counter, timing, etc.) from a given point in the app. In Micrometer, a _metric_ is a single data observation of a meter.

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