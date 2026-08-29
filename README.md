# Enterprise API Performance & State-Machine Load Testing

An automated, pipeline-ready performance testing framework designed to validate complex, multi-role state machines and API scaling under load. Built with **Apache JMeter 5.5** and **Groovy (JSR223)**, this repository demonstrates advanced correlation, dynamic data generation, and CI/CD integration.

## 🚀 Engineering Highlights

Most load tests simply hit an endpoint. This framework validates a complete distributed lifecycle across multiple authenticated user roles (Citizen -> Admin -> Supervisor -> Surveyor).

* **High-Performance JSR223 (Groovy) Engines:** Eliminated legacy BeanShell scripting in favor of compiled Groovy to prevent CPU bottlenecking and memory leaks during high-concurrency execution.
* **Dynamic Localized Data Generation:** Procedurally generates Arabic names, Lebanese mobile prefixes, and dynamic UUIDs using native Java `Random()` classes to bypass database unique-constraint collisions.
* **Multi-Role JWT Token Correlation:** Extracts and passes Bearer tokens across different authorization tiers to test end-to-end security and state transitions (`ESSN_AUTHORIZED` -> `PAY_ENROLLED` -> `PAY_CANCELLED`).
* **Silent Pipeline Assertions:** Uses Groovy to parse complex JSON arrays and assert system state changes without relying on heavy GUI listeners, ensuring the script runs efficiently in headless CI/CD environments.

## ⚙️ Architecture & NFRs

The test plan is parameterized for easy injection into varying environments (QA, Staging, Pre-Prod) via CLI properties.

| Parameter | Default Property | Description |
| :--- | :--- | :--- |
| **Target Host** | `api.aid-platform.internal` | Controlled via `-Jtarget_host` |
| **Thread Count** | `1` | Controlled via `-Jthreads` |
| **Ramp-Up** | `1` | Controlled via `-Jramp_up` |
| **Iterations** | `1` | Controlled via `-Jiterations` |

## 💻 Local Execution (Headless Mode)

To run this test suite locally and generate an HTML dashboard, ensure Java 11+ and JMeter 5.5+ are installed.

```bash
# Execute in non-GUI mode and generate a web report
jmeter -n -t jmeter/aid-card-performance-suite.jmx \
       -Jtarget_host=api.aid-platform.internal \
       -Jthreads=10 \
       -Jramp_up=5 \
       -l jmeter/results.jtl \
       -e -o jmeter/html-report