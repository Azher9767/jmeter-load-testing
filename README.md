# Load and Stress Testing using Apache JMeter

## Project Overview
This project demonstrates **load and stress testing** of a sample web application using **Apache JMeter**.  
The objective is to evaluate application performance under increasing user load and observe system behavior when traffic exceeds normal limits.

As no application URL was specified in the assignment, a publicly available API (**DummyJSON**) was used for testing purposes.

---

## Scope of Testing
- Simulated **10 to 200 concurrent users**
- Tested critical user workflows:
  - User Login
  - Product Search
- Performed:
  - Load testing (expected traffic)
  - Stress testing (traffic beyond expected limits)

---

## Tools Used
- **Apache JMeter 5.6.3**
- DummyJSON Public API
- GitHub

---

## Test Scenarios

### 1. Login API
- Endpoint: `POST /auth/login`
- Purpose: Validate authentication performance under concurrent user load

### 2. Search Product API
- Endpoint: `GET /products/search`
- Purpose: Measure performance of search functionality under load

---

## Test Execution Overview
- Thread Group configured to gradually increase users from **10 to 200**
- Multiple iterations executed to generate sufficient traffic
- Tests continued until performance degradation was observed
- Results captured using JMeter listeners and stored as `.jtl` and `.csv` files

---

## Metrics Collected
- Response Time (Average, Minimum, Maximum)
- Error Percentage
- Throughput (requests per second)
- Data sent and received per second

---

## Project Artifacts
- `jmeter-load-test.jmx` – JMeter test plan
- `results-summary.jtl` – Execution result log
- `results-aggregate.jtl` – Aggregated test results
- `results-summary.csv` – Summary metrics
- `screenshots/` – Execution evidence

---

## Documentation
- High-level project overview and setup details are provided in this README.
- Detailed analysis, findings, and recommendations are available in **REPORT.md**.
