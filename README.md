# 🚀 Camunda 8 Java Job Worker

Java-based workflow orchestration implementation using Camunda 8, Zeebe, BPMN, and Job Workers.

## 📌 Overview

This repository demonstrates the implementation of a BPMN-driven payment workflow using Camunda 8 SaaS and a Java Job Worker. The solution showcases workflow orchestration, service task execution, process variable management, and worker-based task completion using the Camunda Java Client.

The objective is to orchestrate business processes through BPMN while executing business logic externally through Java-based workers, following Camunda 8 best practices.

---

## ⚙️ Key Implementations

✅ Configured Camunda 8 SaaS cluster connectivity

✅ Integrated a Java application with Zeebe

✅ Deployed BPMN workflow definitions to a Camunda cluster

✅ Implemented Job Workers for service task execution

✅ Managed process variables and workflow state

✅ Created and executed process instances programmatically

✅ Processed workflow tasks through Zeebe Job Workers

✅ Utilized OAuth-based authentication and authorization

✅ Monitored workflow execution through Camunda Operate

---

## 🛠️ Technology Stack

* ☕ Java 17
* 📦 Maven
* 🔶 Camunda 8
* 📊 BPMN 2.0
* ⚡ Zeebe
* 🔐 OAuth 2.0

---

## 🔄 Workflow

```text
Payment Request
      ↓
Charge Credit Card
      ↓
Payment Confirmation
```

The workflow demonstrates how a BPMN Service Task can be executed by an external Java Job Worker, enabling process orchestration while keeping business logic decoupled from the workflow engine.

---

## 🌟 Highlights

🔹 BPMN-based workflow orchestration

🔹 Event-driven task execution

🔹 Distributed worker architecture

🔹 Process state management

🔹 Service task implementation using Java

🔹 End-to-end workflow execution

🔹 Camunda SaaS cluster integration

🔹 Zeebe Job Worker development

🔹 Process monitoring through Operate

---

## 📂 Repository Structure

```text
src/main/java/
├── PaymentApplication
├── handler/
│   └── CreditCardServiceHandler
└── service/
    └── CreditCardService

src/main/resources/
└── paymentProcess.bpmn
```

---

## 🚀 Build

```bash
mvn clean package
```

---

## ▶️ Run

Deploy the BPMN process to a Camunda 8 cluster and execute:

```bash
mvn exec:java -Dexec.mainClass="com.camunda.academy.PaymentApplication"
```

---

## 🎯 Outcome

Successfully executed workflow instances through Camunda 8, processed service tasks using Java Job Workers, managed process variables, and completed end-to-end workflow execution while monitoring process state through Camunda Operate.

---

## 💡 Key Concepts Demonstrated

* Workflow Orchestration
* BPMN Service Tasks
* Zeebe Job Workers
* Process Instance Creation
* Process Variable Handling
* OAuth Authentication
* Event-Driven Processing
* Distributed Workflow Execution
* Process Monitoring and Visibility

---

### 🔶 Camunda | ⚡ Zeebe | ☕ Java | 📊 BPMN | 🔄 Workflow Orchestration
