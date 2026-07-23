# Association Volunteer Assignment System

**French-Azerbaijani University**  
**Course:** Advanced Object-Oriented Programming  
**Date:** 15.05.2025

## 👥 Team Members

- Nazim Ganizada
- Aghasalim Agharahimov
- Hamza Nuruzade
- Mahammad Aliyev
- Rahim Rustamov

---

# Table of Contents

1. [Introduction](#introduction)
2. [Project Description](#project-description)
3. [Technologies Used](#technologies-used)
4. [Installation and Running Guide](#installation-and-running-guide)
5. [Code Structure and Explanation](#code-structure-and-explanation)
6. [Key Code Snippets](#key-code-snippets)
7. [Unit Testing](#unit-testing)
8. [Challenges Faced](#challenges-faced)
9. [Future Improvements](#future-improvements)
10. [Deployment Suggestions](#deployment-suggestions)
11. [Conclusion](#conclusion)
12. [Demo Video](#demo-video)

---

# Introduction

This document outlines the development, deployment, and operational guidance for the **Association Volunteer Assignment System**, created as part of the **Advanced Object-Oriented Programming** course at the French-Azerbaijani University.

---

# Project Description

The Association Volunteer Assignment System is a Java-based web application designed to help associations efficiently assign volunteers to services based on their ranked preferences.

The system leverages a **Genetic Algorithm** to optimize volunteer-to-service assignments while providing real-time feedback and updates through **WebSocket** integration.

---

# Technologies Used

- Java 21
- Spring Boot 3.3.3
- Maven
- WebSocket
- HTML5
- CSS3
- JavaScript
- Thymeleaf
- Git
- JUnit

---

# Installation and Running Guide

## Prerequisites

- JDK 21 or later
- Maven 3.6 or later
- Modern web browser (Chrome, Firefox, Edge, etc.)

## Clone the Repository

```bash
git clone https://github.com/aagharahimov/VolunteerAssignmentSystem.git
cd volunteer-assignment-system
```

Alternatively, download the ZIP archive and extract it.

## Build the Project

```bash
mvn clean package
```

## Run the Application

```bash
java -jar target/VolunteerAssignmentSystemApplication-0.0.1-SNAPSHOT.jar
```

## Open in Browser

```
http://localhost:8080
```

---

# Code Structure and Explanation

## Main Application

```java
@SpringBootApplication
@EnableAsync
public class VolunteerAssignmentSystemApplication {

    public static void main(String[] args) {
        SpringApplication.run(
            VolunteerAssignmentSystemApplication.class,
            args
        );
    }
}
```

### Annotations

- `@SpringBootApplication` enables auto-configuration and component scanning.
- `@EnableAsync` allows asynchronous execution for the Genetic Algorithm.

## Architecture

```
Controller
      │
      ▼
Service (Business Logic)
      │
      ▼
Genetic Algorithm
      │
      ▼
Model / Entities
```

### Layers

- **Controller Layer** – Handles HTTP requests.
- **Service Layer** – Contains business logic and optimization algorithms.
- **Model Layer** – Represents application entities.

---

# Key Code Snippets

## Assignment Controller

```java
@PostMapping("/submit-preferences")
public ResponseEntity<String> submitPreferences(
        @RequestBody PreferenceRequest request) {

    assignmentService.saveVolunteerPreferences(request);

    return ResponseEntity.ok(
        "Preferences submitted successfully."
    );
}
```

## Genetic Algorithm Service

```java
public Assignment optimizeAssignments(
        List<Volunteer> volunteers,
        List<Service> services) {

    Population population =
        new Population(volunteers, services);

    for (int i = 0; i < MAX_GENERATIONS; i++) {
        population = evolve(population);
    }

    return population.getBestAssignment();
}
```

---

# Unit Testing

The `GeneticAlgorithmServiceTest` verifies that the Genetic Algorithm produces valid and optimized volunteer assignments.

## Test Example

```java
@Test
void testOptimizeAssignmentsReturnsValidAssignment() {

    List<Volunteer> volunteers = mockVolunteerList();
    List<Service> services = mockServiceList();

    Assignment result =
        gaService.optimizeAssignments(volunteers, services);

    assertNotNull(result);

    assertEquals(
        volunteers.size(),
        result.getAssignments().size()
    );
}
```

This test ensures that:

- The algorithm returns a valid assignment.
- Every volunteer receives an assignment.
- The optimization process completes successfully.

---

# Challenges Faced

- Integrating WebSocket with Spring Boot for real-time updates.
- Implementing a non-trivial Genetic Algorithm from scratch.
- Managing concurrent updates without blocking the user interface.
- Restricting each volunteer to exactly five service preferences.

---

# Future Improvements

- User authentication and role-based authorization.
- PostgreSQL or MySQL database integration.
- Improved exception handling.
- Responsive frontend design.
- Admin dashboard for service management and analytics.
- Better optimization strategies for large datasets.

---

# Deployment Suggestions

### Docker

Containerize the application for easier deployment.

### Cloud Hosting

Deploy on platforms such as:

- AWS EC2
- Microsoft Azure
- Heroku

### Database

Use a remote PostgreSQL or MySQL instance in production.

### CI/CD

Automate testing and deployment using **GitHub Actions**.

---

# Conclusion

The **Association Volunteer Assignment System** demonstrates the practical application of object-oriented programming, optimization algorithms, and modern web technologies to solve real-world volunteer scheduling problems.

With further enhancements such as persistent storage, authentication, and cloud deployment, the system has the potential to evolve into a production-ready volunteer management platform.

---

# Demo Video

🎥 https://youtu.be/qnWqQoz-dRA