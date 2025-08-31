# LawSimplify-MVC
An MVC style software architecture using Java Springboot
Online Legal Simplification and Assistance System Backend
This project is the backend for the "Online Legal Simplification and Assistance System," built with Java Spring Boot following an MVC (Model-View-Controller) architecture.

Overview
The system provides several core functionalities as outlined in the SRS document:

User management and role-based access (Client, Lawyer).

Legal document upload, summarization, and simplification.

Chatbot for legal query resolution.

Lawyer consultation and appointment booking.

Architecture
Model: JPA entities (User, Lawyer, Document, Appointment, Feedback) to represent the data structure and handle database interactions.

Repository: Spring Data JPA interfaces for seamless data access.

Service: The business logic layer (UserService, DocumentService, AppointmentService, ChatbotService) which orchestrates operations and handles business rules.

Controller: RESTful API endpoints (UserController, DocumentController, AppointmentController, ChatbotController) for the frontend to interact with the backend.

The AI/NLP components (Chatbot, Document Simplification) are represented by mock services (ChatbotService) that return placeholder data. These services are designed to be easily replaced with actual API calls to LLMs or other NLP libraries (e.g., Hugging Face, OpenAI) as the project develops.

Tech Stack
Framework: Spring Boot 3

Language: Java 17

Build Tool: Maven

Database: H2 (in-memory for simple demonstration; easily configurable for PostgreSQL/MySQL)

Dependencies:

spring-boot-starter-web: For building RESTful APIs.

spring-boot-starter-data-jpa: For ORM and database access.

h2: An in-memory database for development and testing.

lombok: To reduce boilerplate code (getters, setters, constructors).

How to Run
Prerequisites: Ensure you have Java 17 and Maven installed.

Clone the repository: Not applicable in this context, but you would normally clone the repo.

Navigate to the project directory: cd legal-assistance-backend

Run the application: Use the Maven Spring Boot plugin.

mvn spring-boot:run

Access the API: The application will start on port 8080. You can use tools like Postman or a simple web client to interact with the REST endpoints. The H2 database console is available at http://localhost:8080/h2-console with default settings (jdbc:h2:mem:testdb, username sa, password ``).

API Endpoints (Examples)
POST /api/users/register: Register a new user.

POST /api/documents/upload: Upload a legal document for processing.

POST /api/chatbot/query: Submit a legal query to the chatbot.

POST /api/appointments/book: Book an appointment with a lawyer.

This codebase provides a flexible and maintainable foundation that you can expand upon by implementing the actual AI logic, connecting to a persistent database (like PostgreSQL or MySQL), and integrating with a frontend application.
