# TP_KafkaStream

Welcome to **TP_KafkaStream**! This repository features hands-on mini-projects that showcase real-time stream processing using **Apache Kafka**, **Kafka Streams**, **Spring Boot**, and **Docker**.

## Project Overview

- [`click-counter-app`](./click-counter-app):  
  Simulates user click events, streams them to Kafka, processes the data in real time with Kafka Streams, and provides a REST API to fetch live click counts.

- [`weatherStreamApp`](./weatherStreamApp):  
  Ingests and processes real-time weather data streams from Kafka using Kafka Streams for analytics and transformation.

- [`docker-compose.yaml`](./docker-compose.yaml):  
  Instantly sets up a local Kafka and Zookeeper environment for seamless testing and development of both applications.

## Getting Started

1. **Spin up the Kafka environment:**
   ```bash
   docker-compose up -d
   ```

2. **Choose your app:**
   - Navigate to either `click-counter-app` or `weatherStreamApp`.
   - Follow the specific instructions in each folder to run the producer, stream processor, and consumer components.

3. **Explore and experiment:**
   - Interact with the REST APIs or Kafka topics to see real-time stream processing in action.

---

> ⚡ **Prerequisites:**  
> Ensure you have **Java 17+**, **Maven**, and **Docker** installed for optimal compatibility and performance.
