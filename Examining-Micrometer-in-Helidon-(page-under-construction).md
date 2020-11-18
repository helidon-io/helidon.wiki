# Intro
## What is Micrometer
Micrometer [1] is
>  a simple facade over the instrumentation clients for the most popular monitoring systems

with the aim of insulating application developers from particular metrics implementations and their APIs.

## Micrometer elsewhere

Recent discussions on the MicroProfile mailing list suggest that in an upcoming major release (likely MP Metrics 4.0), MP will adopt Micrometer as the (preferred) API. There has been conversation about perhaps dropping JSON output support. In the Micrometer world, different output formats take the form of different `MeterRegistry` instances which is a bit different from the MP approach and our implementation in which the knowledge of how to format a metric is embedded in each metric's implementation class.

Quarkus supports MP and Micrometer but prefers the Micrometer API, and it provides a Quarkus extension which maps the MP metrics API to Micrometer.

## Terminology

### Meters and metrics
A Micrometer _meter_ refers to what MP refers to as a _metric_: the prescription to collect data of a given type (counter, timing, etc.) from a given point in the app. Micrometer identifies each meter with a name and zero or more tags (as with MP metrics).

In Micrometer, a _metric_ is a single data observation of a meter.

### Registry
In Micrometer, a _registry_ is a collection of meters (and their metrics) to be formatted for output in the same, particular way. For example, there could be one for Prometheus and one for OpenTelemetry. Individual meters are registered with a registry. Micrometer provides a `CompositeRegistry` which is a collection of registries and meters. Adding a meter to a composite registry adds it to all the collected registries, and (it looks as if) a registry added to a composite registry inherits all the previously-registered meters.

By contrast, in Helidon a registry contains a given _category_ of metrics and there are three built-in ones: base, vendor, and application. Plus, each metric implementation knows how to express itself in both Prometheus and JSON formats. 

# Simplest example: adding Micrometer/Prometheus to an app (no changes to Helidon)

Using the Helidon SE quickstart:

1. Add the Micrometer dependency:
    ```xml
    <dependency>
        <groupId>io.micrometer</groupId>
        <artifactId>micrometer-registry-prometheus</artifactId>
        <version>1.6.1</version>
    </dependency>
    ```
1. Create an instance of `PrometheusMeterRegistry` during server start-up and register an endpoint at `/micrometer`:
    `Main#createRouting`
    ```java
        private static Routing createRouting(Config config) {
            MetricsSupport metrics = MetricsSupport.create();
            prometheusMeterRegistry = new PrometheusMeterRegistry(PrometheusConfig.DEFAULT); // [1]
            GreetService greetService = new GreetService(config, prometheusMeterRegistry);   // [2]
            HealthSupport health = HealthSupport.builder()
                    .addLiveness(HealthChecks.healthChecks())   // Adds a convenient set of checks
                    .build();

            return Routing.builder()
                    .register(health)                   // Health at "/health"
                    .register(metrics)                  // Metrics at "/metrics"
                    .get("/micrometer", (req, resp) -> resp.send(prometheusMeterRegistry.scrape())) // [3]
                    .register("/greet", greetService)
                    .build();
        }
    ```
    [1] Creates and saves the Prometheus Micrometer registry instance.  
    [2] Passes the registry to the service so it can create a meter (a counter of all `get` invocations).  
    [3] Sets up the `/micrometer` endpoint which reports the contents of the Micrometer registry.
1. Change `GreetService.java`:
    1. Change constructor:
        ```java
            GreetService(Config config, MeterRegistry meterRegistry) {
                this.meterRegistry = meterRegistry;                          // [1]
                getCounter = meterRegistry.counter("greeting.get");          // [2]
                greeting.set(config.get("app.greeting").asString().orElse("Ciao"));
            }
        ```
    1. Change routing:
        ```java
            public void update(Routing.Rules rules) {
                rules
                    .get((ServerRequest req, ServerResponse resp) -> { // [3]
                        getCounter.increment();
                        req.next();
                    })
                    .get("/", this::getDefaultMessageHandler)
                    .get("/{name}", this::getMessageHandler)
                    .put("/greeting", this::updateGreetingHandler);
            }
         ```
    [1] Saves the meter registry.  
    [2] Creates the counter in the meter registry to count `get`s.  
    [3] Adds a handler for all `get`s which updates the `get` counter.

# Next

The current Helidon implementation rather broadly exposes the MP metrics approach, with separate registries for each category. To maintain backward compatibility, one approach might be to expose a MP-style registry adapter for each of the three MP registries. The adapter translates the MP-style methods to their counterparts on the Micrometer-style registry.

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