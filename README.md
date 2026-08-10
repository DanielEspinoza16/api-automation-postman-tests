# 🚀 API Automation Testing with Postman

## 📌 Project Overview
This repository contains an automated API testing suite built with **Postman** and **JavaScript**, utilizing the highly structured and publicly available **PokéAPI**. The project validates the functionality, performance, and business logic of a complex RESTful web service, simulating real-world backend quality assurance scenarios using relational data.

## 🛠️ Tech Stack & Tools
* **API Client:** Postman
* **Scripting Language:** JavaScript (ES6)
* **Design Pattern:** Environment variables & Data-driven testing concepts
* **Methodologies:** Black-box testing, E2E validation

## 🧪 Test Scenarios Executed
The test scripts cover various levels of quality assurance:
1. **Status Code Validation:** Ensuring endpoints return `200 OK` or appropriate error codes.
2. **Performance Testing:** Validating response times remain under acceptable thresholds (e.g., < 800ms).
3. **JSON Schema & Data Validation:** Checking structural integrity and data types within the JSON payload.
4. **Business Logic Verification:** Validating complex system rules (e.g., ensuring a queried entity, such as a specific Pokémon, accurately reflects its expected programmatic attributes, stats, and logical types).

## 🤖 AI-Driven Workflow Optimization
As part of my modern QA approach, I utilized AI-agentic tools during this project to:
* Accelerate the generation of repetitive JavaScript assertions.
* Optimize this technical documentation for clarity and standard formatting.

## 🚀 How to Run These Tests
1. Download or clone this repository to your local machine.
2. Open **Postman**.
3. Go to `File > Import` and select both `.json` files (the Collection and the Environment).
4. In the top right corner of Postman, select the imported Environment to load the active variables.
5. Open the Collection, click on the **Run** button (Collection Runner), and execute the suite!
