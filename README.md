# AmazonFish Management System

AmazonFish is a management system created for a small aquaculture business. It helps the business manage products, stock, purchases, customers, orders, sales, payments, and reports.

The production source code is private. This public repository shows the main features, architecture, and technologies without sharing private business data.

## About the Project

The system puts daily business tasks in one application. It connects product and stock control with purchases, orders, sales, and payments. It also gives each user access based on their role.

## Main Features

- Product management with images
- Stock movement control
- Customer management and custom product prices
- Purchase and expense management
- Order and sales management
- Proforma documents in PDF
- Payments and payment receipts
- Credit sales, partial payments, and receivables
- Dashboard and business reports
- Sales, financial, and profitability reports
- User management and role-based access

## User Roles

| Role | Main Access |
| --- | --- |
| Admin | Manages users, products, customers, purchases, expenses, payments, stock, and reports |
| Sales | Works with customers, products, orders, and sales within the allowed access |
| Partner | Views product information and works with related orders and sales |

The backend checks permissions for each role. The Flutter app also shows routes and actions based on the current role.

## Architecture

```mermaid
flowchart LR
    A[Flutter Mobile App] --> B[Supabase Authentication]
    A --> C[Spring Boot REST API]
    B --> C
    C --> D[(PostgreSQL)]
    C --> E[Object Storage]
    F[GitHub Actions] --> G[Container Deployment]
    G --> C
```

The Flutter application calls a Spring Boot REST API. Supabase provides authentication and object storage. The backend stores business data in PostgreSQL. A container-based pipeline supports cloud deployment.

## Tech Stack

### Backend

- Java 21
- Spring Boot
- Spring MVC REST API
- Spring Security OAuth2 Resource Server
- Spring Data JPA
- Flyway database migrations
- Apache PDFBox

### Frontend

- Flutter and Dart
- Riverpod
- GoRouter
- Dio
- Android and iOS project support

### Database and Services

- PostgreSQL
- Supabase Auth
- Supabase Storage

### Testing

- Spring Boot tests
- Testcontainers
- Flutter tests and Mocktail

### DevOps and Cloud

- Docker
- GitHub Actions
- Google Cloud Run
- Artifact Registry
- Workload Identity Federation

## Screenshots

Screenshots will be added later. Only images without customer data, financial data, contact details, or private business information will be published.

## Source Code

The production source code is private because this system was developed for a real business.

This public repository only shows the architecture, technologies, and general features of the project.
