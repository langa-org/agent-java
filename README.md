# agent-java

🧩 Java Log Collector Agent

Lightweight and extensible log and metrics collector agent built for Java applications.
Designed as a reference implementation for future cross-language versions (C#, Python, Node.js).

🚀 Overview

The Java Log Collector Agent is a modular agent designed to collect runtime logs and execution metrics from Java and Spring applications.
It leverages aspects (@Monitored) to capture method execution times, statuses, and contextual HTTP information.

This agent can serve as:

- a foundation for observability systems,

- a template for multi-language monitoring agents,

- a demo of good Java engineering practices (AOP, clean architecture, buffers, metrics design).

🏗️ Architecture
Components

|Component	              | Description                                                                                     |
| :---------------------: | :----------------------------------------------------------------------------------------------:|
|Appender	                | Entry point for log capture, initialized using environment variables.                           |
|BuffersFactory	          | Manages in-memory buffers for logs and metrics.                                                 |
|MetricsCollector	        | Interface for collecting execution metrics.                                                     |
|DefaultMetricsCollector	| Default implementation — creates MetricEntry objects and pushes them into the metric buffer.    |
|MetricEntry	            | Data model representing a metric (duration, status, URI, etc.).                                 |
|Aspects	                | AspectJMonitoringAspect and SpringMonitoringAspect capture execution info for annotated methods.|
|@Monitored	              | Annotation to mark methods for monitoring.                                                      |

⚙️ Installation
Prerequisites

- Java 17+
- Maven or Gradle build system
- Log4j2
- (Optional) Spring Boot 3+

Environment Variables

|Variable |	Description	|
| :---------------------: | :----------------------------------------------------------------------------------------------:|
|LANGA_URL |	The ingestion URL (you'll get from the backend after registering an app |
|LANGA_SECRET |	The app secret |


Make sure these are set before the agent starts — otherwise initialization will fail gracefully with clear log messages.

🧠 Usage
1️⃣ Add the dependency

Maven:
<!-- https://mvnrepository.com/artifact/com.capricedumardi/langa-agent -->
<dependency>
    <groupId>com.capricedumardi</groupId>
    <artifactId>langa-agent</artifactId>
    <version>0.0.0-M1</version>
</dependency>


Gradle:
// https://mvnrepository.com/artifact/com.capricedumardi/langa-agent
implementation("com.capricedumardi:langa-agent:0.0.0-M1")

2️⃣ Annotate monitored methods
import com.capricedumardi.agent.core.metrics.Monitored;

@Service
public class UserService {

    @Monitored(name = "getUserById")
    public User getUserById(String id) {
        // Your logic here
        return repository.findById(id);
    }
}

3️⃣ Metrics collected

| Field	 | Description |
| :---------------------: | :----------------------------------------------------------------------------------------------:|
|methodName	|Monitored method’s short signature |
|durationMillis	| Execution time|
|status	| SUCCESS or ERROR |
|uri	| HTTP request path (if applicable) |
|httpMethod |	HTTP verb (if applicable) |
|httpStatus |	HTTP response code (if applicable) |
|timestamp |	Epoch milliseconds of capture |


🔍 Roadmap & Improvements

| Area                     |Description                                     |	Priority                                       |
|:------------------------:|:----------------------------------------------:|:------------------------------------------------:|
|Environment setup |	Validate required env variables before initialization |	🔥 High |
|Error resilience |	Prevent monitoring exceptions from breaking business logic |	🔥 High |
|Thread safety	| Guarantee concurrency safety in buffers |	🔥 High |
|Testing |	Add mocks for BuffersFactory and metrics buffers |	🔥 High |
|Logging |	Reduce verbosity from TRACE to DEBUG |	🟡 Medium |
|Extensibility |	Prepare exporters (HTTP/Kafka/File)	| 🟢 Medium |

🌍 Multi-language Strategy

This Java version will serve as the reference implementation for:

C# — using AspectCore or PostSharp for method interception

Python — decorators for monitoring

Node.js — middleware and function wrappers

All versions will share a common JSON schema for metrics exchange:

``{
  "method": "getUserById",
  "duration": 32,
  "status": "SUCCESS",
  "uri": "/users/42",
  "httpMethod": "GET",
  "httpStatus": 200,
  "timestamp": 1730473000000
}``


🤝 Contributing

We welcome contributions!
To get started:

git clone https://github.com/capricedumardi/log-collector-agent-java.git
cd log-collector-agent-java
mvn clean install


Then open an issue or PR following our contribution guidelines
.


📘 Related Resources

📖 Confluence Documentation

🧩 C# Agent Repository [coming soon]([coming soon](https://github.com/langa-org/agent-c-sharp))

🪶 Python Agent Repository (coming soon)

⚙️ Node.js Agent Repository (coming soon)



## 📄 Licence

This project is under Apache 2.0 license. Check [LICENSE](../LICENSE) for details.

## 🔗 Relevant Links

- [Documentation](https://github.com/langa-org/langa)
- [Examples](https://github.com/langa-org/langa/tree/main/examples)
- [Changelog](CHANGELOG.md)
- [Issues](https://github.com/langa-org/langa/issues)

## 💬 Support

- 📧 Email : contact@capricedumardi.com
- 🐛 Issues : [GitHub Issues](https://github.com/langa-org/langa/issues)

---

Built with ❤️ by  [Caprice du Mardi](https://github.com/langa-org)

