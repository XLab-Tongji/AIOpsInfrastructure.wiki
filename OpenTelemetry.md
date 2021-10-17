### OpenTelemetry

OpenTelemetry is a set of APIs, SDKs, tooling and integrations that are designed for the creation and management of *telemetry data* such as traces, metrics, and logs.

It supports exporting data to a variety of open-source and commercial back-ends.

--------

#### Component

##### Proto

Language independent interface types.

##### Specification

Describes the cross-language requirements and expectations for all implementations. Beyond definition of terms, the specification defines the following:

- **API:** Used to generate telemetry data. Defined per data source as well as for other aspects including baggage and propagators.
- **SDK:** Implementation of the API with processing and exporting capabilities. Defined per data source as well as for other aspects including resources and configuration.
- **Data:** Defines semantic conventions to provide vendor-agnostic implementations as well as the OpenTelemetry protocol (OTLP).

##### Collector

It offers a vendor-agnostic implementation on how to receive, process, and export telemetry data, sending to one or more open-source or commercial back-ends.

#####  Instrumentation Libraries

A library that enables observability for another library is called an instrumentation library.

------

#### Data Source

##### Traces

Traces track the progression of a single request, called a **trace**, as it is handled by services that make up an application. Each unit of work in a trace is called a **span**; a trace is a tree of spans. Spans are objects that represent the work being done by individual services or components involved in a request as it flows through a system. A span contains a **span context**, which is a set of globally unique identifiers that represent the unique request that each span is a part of. 

A trace is comprised of the single *root span* and any number of *child spans*, which represent operations taking place as part of the request. Each span contains metadata about the operation, such as its name, start and end timestamps, attributes, events, and status.

Generally, the lifecycle of a span resembles the following:

- A request is received by a service. The span context is *extracted* from the request headers, if it exists.
- A new span is created as a child of the extracted span context; if none exists, a new root span is created.
- The service handles the request. Additional attributes and events are added to the span that are useful for understanding the context of the request, such as the hostname of the machine handling the request, or customer identifiers.
- New spans may be created to represent work being done by sub-components of the service.
- When the service makes a remote call to another service, the current span context is serialized and forwarded to the next service by *injecting* the span context into the headers or message envelope.
- The work being done by the service completes, successfully or not. The span status is appropriately set, and the span is marked finished.

##### Metrics

A **metric** is a measurement about a service, captured at runtime. Logically, the moment of capturing one of these measurements is known as a **metric event** which consists not only of the measurement itself, but the time that it was captured and associated metadata.

OpenTelemetry defines three *metric instruments* today:

- **counter**: a value that is summed over time – you can think of this like an odometer on a car; it only ever goes up.
- **measure**: a value that is aggregated over time. This is more akin to the trip odometer on a car, it represents a value over some defined range.
- **observer**: captures a current set of values at a particular point in time, like a fuel gauge in a vehicle.

An **aggregation** is a technique whereby a large number of measurements are combined into either exact or estimated statistics about metric events that took place during a time window. 

##### Logs

A **log** is a timestamped text record, either structured (recommended) or unstructured, with metadata. Logs are often used to determine the root cause of an issue and typically contain information about who changed what as well as the result of the change.

##### Baggage

In addition to trace propagation, OpenTelemetry provides a simple mechanism for propagating name/value pairs, called **baggage**.

------

#### Instrumenting

Instrumentation libraries offer a core repository per language.

##### Automatic Instrumentation

###### Add dependencies

In order to enable automatic instrumentation, one or more dependencies need to be added. 

###### Configure OpenTelemetry Instrumentation

Configuration is available via environment variables and possibly language specific means such as system properties in Java.

##### Manual Instrumentation

###### Import the OpenTelemetry API and SDK

###### Configure the OpenTelemetry API

###### Configure the OpenTelemetry SDK

###### Create Telemetry Data

###### Export Data

------

####  Data Collection

The OpenTelemetry Collector offers a vendor-agnostic implementation on how to receive, process, and export telemetry data.

##### Deployment

- **Agent:** A Collector instance running with the application or on the same host as the application (e.g. binary, sidecar, or daemonset).
- **Gateway:** One or more Collector instances running as a standalone service (e.g. container or deployment) typically per cluster, datacenter or region.

##### Components

-  `receivers`: How to get data into the Collector; these can be push or pull based
-  `processors`: What to do with received data
-  `exporters`: Where to send received data; these can be push or pull based

##### Repositories

- Core: Foundational components such as configuration and generally applicable receivers, processors, exporters, and extensions. Offers support for popular open-source projects including Jaeger, Prometheus, and Fluent Bit.
- Contrib: All the components of core plus optional or possibly experimental components. Also contains more specialized or vendor-specific receivers, processors, exporters, and extensions.

----

#### Distributions

A distribution, not to be confused with a fork, is customized version of an OpenTelemetry component.

category

- **“Pure”**
- **“Plus”**
- **“Minus”**
