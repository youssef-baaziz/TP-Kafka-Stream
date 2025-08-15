# Click Counter App

A hands-on example of real-time event tracking and analytics using **Kafka Streams**, **Spring Boot**, and a simple web interface.

---

## 🏗️ Architecture Overview

- **Frontend:**  
  A Spring Boot web app serves a simple HTML page with a button. Each click sends a `click` event (with a random `userId`) to the Kafka topic `clicks`.

- **Stream Processing:**  
  Kafka Streams groups incoming click events by user and maintains a real-time count for each user.

- **Output:**  
  - Aggregated click counts are published to the `click-counts` topic.
  - A REST API (Spring Boot) exposes endpoints to fetch live click counts:
    - `GET /clicks/count/all` — Retrieve click counts for all users.
    - `GET /clicks/count/{userId}` — Retrieve click count for a specific user.

---

## 🚀 Getting Started

1. **Start Kafka (if not already running):**
   ```bash
   docker-compose up -d
   ```

2. **Run the Click Counter App:**
   ```bash
   cd click-counter-app
   mvn spring-boot:run
   ```

## Example Output

```
User: user1 -> Clicks: 3
User: user2 -> Clicks: 5
```

## Interface & Workflow Overview

This application simulates user clicks, processes them using Kafka Streams, and exposes real-time analytics via a REST API.

🔘 Simple HTML interface with a button to trigger a Kafka event (click by a random user).

| Step/Feature                                                                 | Screenshot                                  |
|------------------------------------------------------------------------------|---------------------------------------------|
| 🖥️ Simple HTML interface with a button to trigger a Kafka event              | ![Interface](imgs/interface.png)            |
| 📥 Raw Kafka consumer output for the `clicks` topic (individual user clicks) | ![clicks-consumer](imgs/clicks-consumer.png)|
| 📊 Kafka consumer for `click-counts` topic (aggregated click counts)         | ![click-counts-consumer](imgs/click-counts-consumer.png) |
| 🔍 REST API: Get clicks for a specific user (`GET /clicks/count/{userId}`)   | ![click-count-byID](imgs/click-count-byID.png) |
| 🧾 REST API: View all users' click counts (`GET /clicks/count/all`)           | ![click-count-all](imgs/click-count-all.png) |



