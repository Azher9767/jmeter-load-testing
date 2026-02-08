# Load and Stress Testing Report using Apache JMeter

# Executive Summary
This report presents the results of load and stress testing performed using Apache JMeter on selected API endpoints.
The test simulated 10 to 200 concurrent users to evaluate system performance, stability, and error behavior.
While average response times remained under acceptable limits, error rates increased significantly under high load,
indicating performance degradation during stress conditions.
The findings help identify system limitations and provide recommendations for performance improvement.

## 1. Introduction
This report presents the results of a load and stress testing exercise conducted using **Apache JMeter**.
The objective was to analyze application performance under increasing user load, identify system limits, and observe behavior during stress conditions.

Since no specific application URL was provided, a publicly available API (**DummyJSON**) was selected for testing.

---

## 2. Objectives
The key objectives of this testing activity were:

- Simulate **10 to 200 concurrent users**
- Measure response time and throughput under load
- Observe error trends as load increases
- Identify performance degradation points
- Analyze system bottlenecks and limitations

---

## 3. Test Environment
- **Tool:** Apache JMeter 5.6.3
- **Test Type:** Load and Stress Testing
- **APIs Tested:**
  - Login API (`POST /auth/login`)
  - Search Product API (`GET /products/search`)
- **Execution Mode:** GUI-based execution with result listeners

---

## 4. Test Scenarios
Two primary user scenarios were tested:

### Login Scenario
Simulates multiple users attempting to authenticate concurrently and measures response time, error rate, and stability.

### Search Product Scenario
Simulates concurrent users searching for products and evaluates system behavior for read-heavy operations.

Both scenarios were executed together to reflect realistic user interaction patterns.

---

## 5. Test Execution Strategy
- Thread Group configured to gradually increase users from **10 to 200**
- Load increased step-by-step to observe performance changes
- Multiple iterations executed at each load level
- Results captured in `.jtl` and `.csv` formats for analysis

---

## 6. Performance Metrics Analyzed
The following metrics were evaluated:

- Average, Minimum, and Maximum Response Time
- Error Percentage
- Throughput (requests per second)
- Data sent and received per second

---

## 7. Results Summary
Key observations from the test execution include:

- Average response times remained below **300 ms** for both APIs.
- Peak throughput reached approximately **170 requests per second**.
- Error rates increased significantly with higher concurrency, reaching around **72%**.
- Despite high error rates, the system continued processing requests, indicating tolerance under stress conditions.

---

## 8. Analysis and Observations
- Under normal load conditions, the system showed stable response times and acceptable performance.
- As concurrency increased, authentication-related failures became frequent.
- High error rates were primarily caused by:
  - Authentication failures under heavy concurrency
  - API rate limiting and security restrictions
- These results clearly distinguish **load testing behavior** from **stress testing behavior** and highlight the system’s breaking point.

---

## 9. Bottlenecks Identified
- Authentication endpoint sensitivity under concurrent access
- Rate limiting imposed by the API provider

---

## 10. Recommendations
Based on the findings, the following improvements are recommended:

- Improve authentication token handling and concurrency management
- Introduce caching for frequently accessed data
- Apply rate limiting and request throttling strategies
- Optimize backend services to handle higher concurrent loads

---

## 11. Conclusion
This load and stress testing exercise successfully demonstrated how application performance degrades as user load increases.
Apache JMeter proved effective in identifying performance limits and bottlenecks.
The insights from this testing can be used to improve system scalability, reliability, and overall user experience.
