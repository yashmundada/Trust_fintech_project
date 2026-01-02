This project implements a high-concurrency client–server transaction processing system using Spring Boot and Java concurrency utilities.

Two independent client systems (Bank A and Bank B) send transaction requests concurrently to a central server, which processes incoming XML-based requests.

The system is designed to handle 6000+ concurrent requests, validated through Apache JMeter load testing.

🏗 System Architecture
bank-a-client  ─┐
                ├──► central-server
bank-b-client  ─┘

Components

Central Server

Single REST API

Accepts XML requests

Logs and processes transactions

Bank A Client

Accepts JSON requests

Generates unique transaction ID

Converts JSON → XML

Forwards request to central server

Bank B Client

Same behavior as Bank A

Runs independently on a different port

📂 Project Structure
client-server-load-test
│
├── central-server
│   └── src/main/java
│
├── bank-a-client
│   └── src/main/java
│
├── bank-b-client
│   └── src/main/java
│
├── Jmeter
│   ├── load-test.jmx
│   └── screenshots
│
└── README.md

🔗 API Details
🔹 Bank Client API (Bank A & Bank B)

Endpoint

POST /bank/transaction


Request (JSON)

{
  "customerId": 892345,
  "fromAccount": "1234567890",
  "toAccount": "9876543210",
  "amount": 1250.75,
  "currency": "INR"
}


Response (JSON)

{
  "trxId": "TRX-2026-000001",
  "status": "FORWARDED",
  "message": "Transaction forwarded to server"
}

🔹 Central Server API

Endpoint

POST /server/process


Request (XML)

<TransactionRequest>
  <TrxId>TRX-2026-000001</TrxId>
  <BankId>BANK_A</BankId>
  <CustomerId>892345</CustomerId>
  <FromAccount>1234567890</FromAccount>
  <ToAccount>9876543210</ToAccount>
  <Amount>1250.75</Amount>
  <Currency>INR</Currency>
  <Timestamp>2026-01-02T17:00:00+05:30</Timestamp>
</TransactionRequest>


Response

RECEIVED

⚙️ Ports Configuration
Service	Port
Central Server	8080
Bank A Client	8081
Bank B Client	8082
🚀 How to Run the Application
1️⃣ Start Central Server
cd central-server
mvn spring-boot:run

2️⃣ Start Bank A Client
cd bank-a-client
mvn spring-boot:run

3️⃣ Start Bank B Client
cd bank-b-client
mvn spring-boot:run

🧪 Load Testing (JMeter)

Tool: Apache JMeter

Concurrent Users: 6000

Target API:

http://localhost:8081/bank/transaction


Test Plan: Located in /Jmeter/load-test.jmx

Result screenshots included under /Jmeter/screenshots




