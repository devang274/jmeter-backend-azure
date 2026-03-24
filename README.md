# jmeter-backend-azure

[![Build and publish](https://github.com/adrianmo/jmeter-backend-azure/actions/workflows/maven.yml/badge.svg)](https://github.com/adrianmo/jmeter-backend-azure/actions/workflows/maven.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.txt)
[![JMeter Version](https://img.shields.io/badge/JMeter-5.4.1%2B-blue)](https://jmeter.apache.org/)
[![Latest Release](https://img.shields.io/github/v/release/adrianmo/jmeter-backend-azure)](https://github.com/adrianmo/jmeter-backend-azure/releases)

> A JMeter Backend Listener plugin that streams test results in real time to **Azure Application Insights**.

---

## Table of Contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Installation](#installation)
  - [Option A: JMeter Plugins Manager](#option-a-jmeter-plugins-manager)
  - [Option B: Manual Installation](#option-b-manual-installation)
- [Configuration](#configuration)
  - [Parameters](#parameters)
  - [Custom Properties](#custom-properties)
- [Metrics Reference](#metrics-reference)
- [Visualization](#visualization)
- [Building from Source](#building-from-source)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

**JMeter Backend Azure** is a JMeter plugin that implements the [Backend Listener](https://jmeter.apache.org/usermanual/component_reference.html#Backend_Listener) interface to forward sampler results to [Azure Application Insights](https://docs.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview) during a test run.

This enables you to:

- Monitor test execution **in real time** via the Live Metrics Stream
- Store and query all request telemetry in Application Insights **Logs (Analytics)**
- Filter, split, and visualize performance data using **Azure Monitor Workbooks** or **Dashboards**
- Attach custom dimension properties (e.g., environment, build version) to every telemetry record

---

## Requirements

| Requirement | Version |
|---|---|
| Apache JMeter | 5.4.1 or later |
| Java | 8 or later |
| Azure Application Insights | Any active instance |

---

## Installation

### Option A: JMeter Plugins Manager

> Available at [https://jmeter-plugins.org/](https://jmeter-plugins.org/)

1. Install the [JMeter Plugins Manager](https://jmeter-plugins.org/wiki/PluginsManager/) JAR into `$JMETER_HOME/lib/ext/` if not already present.
2. Open JMeter → **Options** → **Plugins Manager**.
3. In the **Available Plugins** tab, search for **`Azure Backend Listener`**.
4. Check the plugin and click **Apply Changes and Restart JMeter**.

> If the plugin does not appear yet, use the manual installation method below and check [https://jmeter-plugins.org/](https://jmeter-plugins.org/) for the latest availability.

### Option B: Manual Installation

1. Download the latest JAR from the [Releases](https://github.com/adrianmo/jmeter-backend-azure/releases) page:
   ```
   jmeter.backendlistener.azure-<VERSION>.jar
   ```

2. Copy the JAR to your JMeter extensions directory:
   ```bash
   mv jmeter.backendlistener.azure-<VERSION>.jar $JMETER_HOME/lib/ext/
   ```

3. Restart JMeter. The plugin will be loaded automatically.

---

## Configuration

In your Test Plan, add a Backend Listener:

**Right-click Thread Group** → **Add** → **Listener** → **Backend Listener**

Set the **Backend Listener implementation** to:

```
io.github.adrianmo.jmeter.backendlistener.azure.AzureBackendClient
```

### Parameters

| Parameter | Description | Required | Default |
|---|---|---|---|
| `connectionString` | The [Connection String](https://docs.microsoft.com/en-us/azure/azure-monitor/app/sdk-connection-string?tabs=java) of your Application Insights instance (e.g., `InstrumentationKey=...;IngestionEndpoint=...`) | **Yes** | _(empty)_ |
| `testName` | Name used to identify and filter this test run in Application Insights | **Yes** | `jmeter` |
| `liveMetrics` | When `true`, enables the [Live Metrics Stream](https://docs.microsoft.com/en-us/azure/azure-monitor/app/live-stream) for real-time monitoring | No | `true` |
| `samplersList` | Semicolon-separated (`;`) list of sampler names to include. If empty, all samplers are collected | No | _(empty)_ |
| `useRegexForSamplerList` | When `true`, treats `samplersList` as a regular expression pattern | No | `false` |
| `responseHeaders` | Semicolon-separated (`;`) list of response header names to capture as `aih.<header>` properties | No | _(empty)_ |
| `logResponseData` | Controls when response body is captured as `ResponseData`. Options: `Always`, `OnFailure`, `Never` | No | `OnFailure` |
| `logSampleData` | Controls when sample (request) data is captured as `SampleData`. Options: `Always`, `OnFailure`, `Never` | No | `OnFailure` |
| `instrumentationKey` | ⚠️ **Deprecated** — use `connectionString` instead. The bare Instrumentation Key of your Application Insights instance | No | _(empty)_ |

*Example configuration in JMeter:*

![Screenshot of configuration](docs/configuration.png "Screenshot of JMeter Backend Listener configuration")

### Custom Properties

Any parameter whose name starts with `ai.` is forwarded to Application Insights as a **custom dimension** on every telemetry record. This is useful for tagging test data with contextual information.

**Example:**

| Parameter Name | Value |
|---|---|
| `ai.environment` | `staging` |
| `ai.buildVersion` | `1.4.2` |
| `ai.team` | `platform` |

These appear as filterable custom dimensions in the Application Insights **Requests** table.

---

## Metrics Reference

Each sampler result is sent as a `request` telemetry item to Application Insights with the following properties:

| Property | Description |
|---|---|
| `name` | Value of `testName` parameter — used to identify the test run |
| `TestStartTime` | Timestamp when the JMeter test started |
| `SampleStartTime` | Timestamp when the individual sample started |
| `SampleEndTime` | Timestamp when the individual sample ended |
| `ResponseCode` | HTTP response code (or sampler-specific code) |
| `Duration` | Elapsed time in milliseconds |
| `URL` | Request URL |
| `SampleLabel` | Sampler label / transaction name |
| `SampleCount` | Number of samples in this result |
| `ErrorCount` | Number of errors |
| `Bytes` | Bytes received |
| `SentBytes` | Bytes sent |
| `ConnectTime` | Connection time in milliseconds |
| `IdleTime` | Idle time in milliseconds |
| `ThreadName` | JMeter thread name |
| `GrpThreads` | Number of active threads in the thread group |
| `AllThreads` | Total active threads across all thread groups |
| `aih.<HeaderName>` | _(Optional)_ Value of a captured response header (one property per header in `responseHeaders`) |
| `ResponseData` | _(Optional)_ Response body, truncated to 1024 characters. Controlled by `logResponseData` |
| `SampleData` | _(Optional)_ Sample (request) data, truncated to 1024 characters. Controlled by `logSampleData` |

---

## Visualization

### Application Insights Logs

Query your results in **Application Insights → Logs** using the `requests` table:

```kusto
requests
| where timestamp > datetime("2024-01-01T00:00")
| where name == "my-test-run"
| project timestamp, url, duration, resultCode, customDimensions
| order by timestamp asc
```

![Request duration chart](docs/requestduration.png "Example: request duration over time in Application Insights")

### Live Metrics Stream

When `liveMetrics` is set to `true`, open **Application Insights → Live Metrics** during your test to see request rate, response times, and failure rate updated every second.

![Live Metrics Stream](docs/livemetrics.png "Example: Live Metrics Stream during an active JMeter test")

---

## Building from Source

Requirements: Java 8+, Maven 3.x, `JAVA_HOME` set.

```bash
# Clone the repository
git clone https://github.com/adrianmo/jmeter-backend-azure.git
cd jmeter-backend-azure

# Run tests
mvn test

# Build the plugin JAR (output in target/)
mvn clean package
```

The built JAR will be at:

```
target/jmeter.backendlistener.azure-<VERSION>.jar
```

Copy it to `$JMETER_HOME/lib/ext/` and restart JMeter.

### Continuous Integration

The GitHub Actions workflow ([`.github/workflows/maven.yml`](.github/workflows/maven.yml)) runs on every push and pull request to `master`. When a GitHub Release is published, the workflow automatically builds the versioned JAR and attaches it to the release.

---

## Contributing

Contributions are welcome! You can:

- Report bugs or request features via [Issues](https://github.com/adrianmo/jmeter-backend-azure/issues)
- Fork the repository and open a [Pull Request](https://github.com/adrianmo/jmeter-backend-azure/pulls)

Please ensure all tests pass (`mvn test`) before submitting a PR.

---

## License

This project is licensed under the [MIT License](LICENSE.txt).

---

> This plugin is inspired by the [Elasticsearch](https://github.com/delirius325/jmeter-elasticsearch-backend-listener) and [Kafka](https://github.com/rahulsinghai/jmeter-backend-listener-kafka) backend listener plugins.
