# 🚀 Performance Testing with K6, InfluxDB and Grafana

This project performs **load and performance testing** using **K6**, with results stored in **InfluxDB** and visualized in **Grafana**.

---

## 📌 **Prerequisites**
Before running the tests, make sure you have installed:
- **Docker Desktop** 🐳 ([Download here](https://www.docker.com/get-started))
- **Node.js** ⚡ ([Download here](https://nodejs.org/))
- **K6** ([Install via CLI](https://k6.io/docs/getting-started/installation/))

---

## ⚙️ **Project Setup**
Now, follow the steps below to set up the environment correctly:

### **1️⃣ Clone the repository and navigate to the project folder**
```sh
git clone https://github.com/your-repository/testes-k6.git
cd testes-k6
```

## 🚀 How to Run the Tests

Now that everything is configured, you can run load tests and monitoring in K6. Just choose one of the methods below:

1️⃣ Run the test and send the results to InfluxDB/Grafana
k6 run --out influxdb=http://localhost:8086/k6 src/tests/test.js

📊 Visualize the Results in Grafana
After running the tests and sending the data to InfluxDB, you can access Grafana and view the performance charts.

2️⃣ Access Grafana by opening the following link in your browser:
http://localhost:3000

3️⃣ Log in with the default credentials:

Username: admin
Password: admin

4️⃣ Check the main Grafana dashboards:
✔ Errors Per Second → Checks the rate of HTTP errors (429, 500, etc.)
✔ Request Duration → Monitors response times of requests
✔ Success & Failures → Shows the success and failure rate of tests

---

### **📌 Main Architecture Components**
Each file has a specific role, ensuring modularity and organization:

#### **1️⃣ `config/` - Configuration and Metrics Management**
📌 **This folder contains files that control metrics and test behavior.**  
- **`metricas.js`** → Manages and sends metrics such as response times, failures, success rate, and Apdex Score.
- **`thresholds.js`** → Defines criteria to abort tests (example: if the failure rate is above 1%).
- **`verifyResponse.js`** → Validates received HTTP responses, recording and monitoring failures.

#### **2️⃣ `tests/` - K6 Test Implementation**
📌 **Contains the scripts used to execute load tests.**
- **`test.js`** → Main test code that calls the defined APIs and records metrics.

#### **3️⃣ `utils/` - Auxiliary Tools**
📌 **Scripts that facilitate the execution and manipulation of requests**
- **`httpRequest.js`** → Makes HTTP requests, abstracting the logic to facilitate future test modifications.

#### **4️⃣ `reports/` - Generated Reports**
📌 **After test execution, performance reports are stored here, making it easier to analyze the results.**

#### **5️⃣ `docker-compose.yml` - Environment Configuration**
📌 **File that configures the InfluxDB, Grafana, and K6 containers to run tests automatically.**

---

### **📌 Architecture Execution Flow**
1️⃣ The **`test.js`** file initiates test execution.  
2️⃣ **HTTP calls are made by `httpRequest.js`**, which manages the requests.  
3️⃣ **HTTP status and response times are validated by `verifyResponse.js`**.  
4️⃣ Results are **recorded in `metricas.js`**, which sends data to InfluxDB.  
5️⃣ If the **`thresholds.js`** rules are violated, the **test can be aborted automatically**.  
6️⃣ Results are visualized in **real-time in Grafana**.  

---

### **📌 Benefits of Modularized Architecture**
✅ **Separation of concerns** → Organized and easy-to-maintain code.  
✅ **Code reusability** → Functions like `recordMetrics()` and `verifyResponse()` can be reused in different tests.  
✅ **Easy to scale** → We can easily add new tests without modifying the general structure.  
✅ **Efficient monitoring** → Integration with InfluxDB and Grafana allows tests to be analyzed in real-time.  

---
