# 🚀 High-Load SMS Router System — Core Java Concurrency

[![Java Version](https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Build Tool](https://img.shields.io/badge/Maven-3.8%2B-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)](https://maven.apache.org/)
[![Concurrency](https://img.shields.io/badge/Pattern-Producer--Consumer-blue?style=for-the-badge)](https://en.wikipedia.org/wiki/Producer%E2%80%93consumer_problem)
[![SOLID](https://img.shields.io/badge/Architecture-Strategy%20Pattern-brightgreen?style=for-the-badge)](https://en.wikipedia.org/wiki/Strategy_pattern)

A production-grade **Core Java multithreaded simulation** of a Telecom SMS Routing Gateway designed to process massive bursts of incoming text messages asynchronously. This project demonstrates classic concurrency patterns, thread pool optimization, prefix-based routing, and **Backpressure management** under heavy load.

---

## 🏛️ System Architecture

The router architecture is built around the **Producer-Consumer design pattern** using a bounded `BlockingQueue` and a fixed worker thread pool (`ExecutorService`).

```mermaid
graph TD
    subgraph Ingestion Layer ["📡 Ingestion Layer (SMS Gateway)"]
        P1[SMS Producer Thread]
    end

    subgraph Buffer Layer ["🛡️ Buffer & Backpressure Layer"]
        BQ[["ArrayBlockingQueue<SmsMessage><br/>(Bounded Capacity: 15)"]]
    end

    subgraph Processing Layer ["⚙️ Processing Layer (SmsRouterService)"]
        DT(Dispatcher Thread)
        subgraph Pool ["ExecutorService (4 Worker Threads)"]
            W1[Worker Thread 1]
            W2[Worker Thread 2]
            W3[Worker Thread 3]
            W4[Worker Thread 4]
        end
    end

    subgraph Strategy Layer ["🎯 Strategy Routing (Mobile Operators)"]
        OH[OrangeHandler<br/>Prefix: +3736]
        MH[MoldcellHandler<br/>Prefix: +3737]
        UH[UnknownOperatorHandler<br/>Fallback]
    end

    P1 -- "1. queue.put(sms)<br/>(Blocks when FULL)" --> BQ
    BQ -- "2. queue.take()<br/>(Blocks when EMPTY)" --> DT
    DT -- "3. executor.submit(task)" --> Pool
    W1 --> OH & MH & UH
    W2 --> OH & MH & UH
    W3 --> OH & MH & UH
    W4 --> OH & MH & UH
```

---

## 🎙️ Interview Talking Points & Design Decisions

This project is tailored to demonstrate advanced Java concepts commonly asked in technical interviews at top engineering companies (e.g., *Amazon, Endava, Orange, CrowdStrike*).

### 1. Why `ExecutorService` instead of `new Thread()`?
* **OS Overhead & Memory Bounding:** Creating a native OS thread per SMS under high traffic (e.g., 10,000 SMS/sec) quickly causes stack memory exhaustion and throws `java.lang.OutOfMemoryError: unable to create new native thread`.
* **Thread Reuse:** An `ExecutorService` maintains a reusable pool of worker threads. When a worker finishes delivering a message, it immediately picks up the next task from the queue, eliminating thread initialization and teardown overhead.
* **Controlled Concurrency:** A fixed thread pool (`Executors.newFixedThreadPool(4)`) bounds concurrent SMSC connections to match downstream network capacity or CPU cores.

### 2. The Producer-Consumer Architecture & Backpressure
* **Speed Mismatch Decoupling:** Ingesting SMS messages from API gateways happens at an unpredictable, bursty rate. Delivery to mobile operators (Orange/Moldcell SMSCs) is slower due to network I/O and latency. The `BlockingQueue` acts as a shock absorber.
* **What is Backpressure?** We use an `ArrayBlockingQueue` with a **bounded capacity**. When consumer threads cannot keep up with an incoming traffic burst, the queue fills up. At capacity, the producer calling `queue.put(sms)` is **blocked** until a worker thread frees up a slot.
* **Server Survival:** Instead of crashing with Heap Overflow (`OutOfMemoryError`), backpressure naturally throttles the upstream ingestion threads, signaling API gateways or load balancers to rate-limit external clients gracefully.

### 3. Strategy Pattern & SOLID Principles (Open/Closed Principle)
* **Decoupled Routing:** The `OperatorHandler` functional interface separates *routing decisions* from *delivery logic*.
* **Zero-Modification Scaling:** Adding a new telecom operator (e.g., *Unité* with prefix `+3738`) requires creating a new handler class implementing `OperatorHandler` and registering it in the routing map. Zero existing classes are modified.

### 4. Thread Safety via Immutability & Statelessness
* **Immutable POJO:** `SmsMessage` declares all fields as `final`. Immutable objects are inherently thread-safe and can be passed across concurrent queues without synchronization primitives (`synchronized` or locks).
* **Stateless Handlers:** Operator handlers contain no mutable instance state, allowing them to be shared safely across all concurrent worker threads simultaneously.

### 5. Graceful Shutdown Lifecycle
* Never terminate a server abruptly with `System.exit(0)` or hard thread interrupts during high-volume messaging.
* The application calls `executorService.shutdown()`, preventing new task submissions while allowing in-flight queued SMS messages to complete delivery safely, guaranteeing zero message loss.

---

## 📂 Project Structure

```text
com.smsrouter
 ├── model
 │    └── SmsMessage.java            # Immutable POJO with UUID-based identifiers
 ├── handler
 │    ├── OperatorHandler.java       # Strategy functional interface
 │    ├── OrangeHandler.java         # Handler for Orange Moldova (+3736)
 │    ├── MoldcellHandler.java       # Handler for Moldcell Moldova (+3737)
 │    └── UnknownOperatorHandler.java  # Safety fallback for international/unknown prefixes
 ├── service
 │    └── SmsRouterService.java      # Consumer engine managing BlockingQueue & ExecutorService
 ├── producer
 │    └── SmsProducer.java           # High-load traffic generator simulating burst ingestion
 └── SmsRouterApplication.java       # Main entry point running the simulation
```

---

## 🚀 How to Build and Run

### Prerequisites
* **Java Development Kit (JDK) 17** or higher
* **Apache Maven** (optional, standard `javac` can also be used)

### Option 1: Using Maven (Recommended)
Clone the repository and run using the Maven Exec Plugin:
```bash
git clone https://github.com/yourusername/high-load-sms-router.git
cd high-load-sms-router

# Compile and run the simulation
mvn clean compile exec:java
```

### Option 2: Direct Java CLI
If you don't have Maven installed, compile and execute directly with JDK tools:
```bash
# Create build output directory
mkdir -p out

# Compile all source files
javac -d out src/main/java/com/smsrouter/model/*.java src/main/java/com/smsrouter/handler/*.java src/main/java/com/smsrouter/service/*.java src/main/java/com/smsrouter/producer/*.java src/main/java/com/smsrouter/SmsRouterApplication.java

# Run application
java -cp out com.smsrouter.SmsRouterApplication
```

---

## 📊 Sample Simulation Output

When executing the application, you will observe real-time color-coded console logs demonstrating thread allocation, operator routing, and backpressure in action:

```text
=======================================================================================
                   HIGH-LOAD SMS ROUTER SYSTEM - CORE JAVA SIMULATION                   
      Demonstrating Producer-Consumer, BlockingQueue Backpressure & Thread Pools       
=======================================================================================
[INIT] Initialized ArrayBlockingQueue with bounded capacity: 15
[ROUTER SERVICE] Starting SMS Router Service with thread pool... 
[INIT] Started Consumer ExecutorService with 4 worker threads.

[PRODUCER] Starting SMS burst generation: 100 messages...
[ORANGE  ] Thread: pool-1-thread-1      | Delivered: SmsMessage{id='a491fe50', from='+37369408969', to='+37365831872', text='Welcome to Moldova! Special ro...'}
[MOLDCELL] Thread: pool-1-thread-2      | Delivered: SmsMessage{id='c835053b', from='+37361919728', to='+37371210097', text='Emergency alert: Heavy rain ex...'}
[BACKPRESSURE ALERT] Queue is FULL! Producer thread [Sms-Gateway-Producer] BLOCKED waiting for consumers...
[ORANGE  ] Thread: pool-1-thread-3      | Delivered: SmsMessage{id='90c75902', from='+37365569479', to='+37363856879', text='Flash sale! 50% off on all tel...'}
[UNKNOWN ] Thread: pool-1-thread-4      | No route for: SmsMessage{id='373baa74', from='+37364284630', to='+40723332660', text='Flash sale! 50% off on all tel...'}

[MONITOR] All SMS messages ingested. Waiting for worker threads to drain queue...
[ROUTER SERVICE] Initiating graceful shutdown... 
[ROUTER SERVICE] Shutdown complete. All threads stopped safely.
[SUCCESS] High-Load SMS Router simulation completed successfully.
```

---

## 📝 License
This project is open-source and available under the [MIT License](LICENSE).
