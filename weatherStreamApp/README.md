# Weather Stream App

A real-time data processing application built with **Kafka Streams** and **Spring Boot** that ingests, transforms, and analyzes simulated weather data.

## Features

- **Real-time Ingestion:** Consumes weather metrics (e.g., temperature, humidity) from a Kafka topic.
- **Stream Processing:** 
  - Filters out records where temperature exceeds a configurable threshold (e.g., > 30°C).
  - Converts temperature from Celsius to Fahrenheit.
  - Aggregates and computes average temperature and humidity per weather station.
- **Output:** Writes processed and aggregated results to a dedicated Kafka topic, ready for downstream consumers or dashboards.

## Quick Start

1. **Start Kafka & Zookeeper:**
   ```bash
   docker-compose up -d
   ```

2. **Run the Weather Stream App:**
   ```bash
   cd weatherStreamApp
   mvn spring-boot:run
   ```

3. **Feed Weather Data:**
   - Ensure a Kafka topic (e.g., `weather-data`) exists.
   - Produce JSON-formatted weather events to this topic. Each event should follow:
     ```json
     {
       "station": "StationName",
       "temperature": 23.5,
       "humidity": 60
     }
     ```

     | Step/Feature                                                                 | Screenshot                                  |
     |------------------------------------------------------------------------------|---------------------------------------------|
     | 🖥️ Weather data producer sends JSON events to Kafka (`weather-data` topic)   | ![Producer](imgs/weather-producer.png)      |
     | 📊 Kafka Streams processes and aggregates weather data in real time          | ![Stream-Processing](imgs/stream-processing.png) |
     | 📈 Downstream consumer or dashboard displays processed results                | ![Dashboard](imgs/weather-dashboard.png)    |

