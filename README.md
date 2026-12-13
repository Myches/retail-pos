
# MiCO POS

**A Desktop Point-of-Sale and Retail Management System**

MiCO POS is a Windows-based Point-of-Sale (POS) application designed to help retail businesses manage sales, products, inventory, transactions, returns, and business operations from a centralized system.

Built with Next.js, TypeScript, Prisma, SQLite, and Electron, MiCO POS combines a modern web-based application interface with a standalone Windows desktop experience.

The application follows an offline-first approach, using a local SQLite database for persistent data storage. It is packaged as a Windows desktop application, allowing businesses to operate without depending on a traditional cloud-hosted database or external web server.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Application Architecture](#application-architecture)
- [Project Structure](#project-structure)
- [Database Design](#database-design)
- [Getting Started](#getting-started)
- [Environment Configuration](#environment-configuration)
- [Running the Application](#running-the-application)
- [Building for Production](#building-for-production)
- [Windows Desktop Packaging](#windows-desktop-packaging)
- [Database and Data Storage](#database-and-data-storage)
- [Backup and Recovery](#backup-and-recovery)
- [Security Considerations](#security-considerations)
- [Troubleshooting](#troubleshooting)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## Project Overview

Traditional retail operations often require business owners to manage inventory, sales records, stock movements, and transactions across different systems or manually maintained records.

MiCO POS brings these operations together in one application.

The system provides a centralized interface for managing retail activities, including:

- Product and inventory management.
- Point-of-sale checkout operations.
- Sales transaction management.
- Product returns.
- Stock movement tracking.
- Business reporting and analytics.
- Staff management.
- Application settings.
- Database backup and recovery.

The application is designed primarily for Windows environments, with an emphasis on local data storage, usability, and straightforward deployment.

### Project Objectives

1. Simplify everyday retail sales operations.
2. Provide centralized product and inventory management.
3. Maintain structured records of sales and stock movements.
4. Provide reporting and analytics for business monitoring.
5. Minimize dependence on external hosting infrastructure.
6. Provide a standalone Windows installation experience.
7. Protect business data through local database storage and backup capabilities.

---

## Key Features

### 1. Dashboard

The dashboard provides a centralized entry point for monitoring business operations.

It is designed to give users access to important business information and application functionality.

### 2. Product Management

The product management module handles product records and related information.

Capabilities include:

- Creating and managing products.
- Maintaining product names and descriptions.
- Assigning product SKUs and barcodes.
- Organizing products by category.
- Defining product units.
- Managing selling and cost prices.
- Maintaining product images.
- Activating and deactivating products.

### 3. Inventory Management

The inventory module provides functionality for managing product stock.

It supports:

- Monitoring available stock quantities.
- Managing stock levels.
- Configuring low-stock thresholds.
- Tracking stock movements.
- Maintaining inventory records.
- Monitoring changes in stock quantities.

### 4. Point-of-Sale Checkout

The checkout module provides the interface for processing retail sales.

It connects product information, inventory records, and sales transactions within one workflow.

### 5. Sales Management

The sales module provides access to recorded sales transactions.

It allows business operations to be reviewed through the sales interface.

### 6. Returns Management

The returns module provides functionality for managing product return operations and maintaining related records.

### 7. Reports and Analytics

The application includes reporting and analytics functionality to help users review business activity.

The reporting module is supported by dedicated API endpoints for retrieving application data.

### 8. Staff Management

MiCO POS includes an administrative staff management module.

Staff-related functionality is accessible through the administration area.

### 9. Application Settings

The settings module provides an administrative interface for managing application configuration.

### 10. Backup and Recovery

Database backup and recovery functionality is included in the Windows desktop application.

The packaged application includes backup and restore scripts and a portable Python runtime to support these operations.

---

## Technology Stack

MiCO POS uses a combination of modern frontend, backend, database, and desktop technologies.

| Technology | Purpose |
|---|---|
| Next.js 16.4.3 | Application framework |
| React | User interface |
| TypeScript | Application development |
| Prisma ORM 6.19.3 | Database access and management |
| SQLite | Local relational database |
| Electron 45.2.3 | Windows desktop runtime |
| Electron Builder 26.18.0 | Windows application packaging |
| Node.js | JavaScript runtime |
| Python | Supporting backup and recovery operations |

### Why These Technologies?

**Next.js:** Provides the application framework, routing, frontend rendering, and API functionality.

**TypeScript:** Provides static typing and helps maintain consistency across the application.

**Prisma:** Provides a structured interface for interacting with the SQLite database, managing database models, and executing migrations.

**SQLite:** Provides lightweight relational database storage without requiring a separately managed database server.

**Electron:** Packages the application into a standalone desktop application that can run on Windows.

**Electron Builder:** Handles the packaging and generation of Windows installation files.

---

## Application Architecture

MiCO POS uses a layered application architecture.

The application consists of the following major components:

1. Presentation layer.
2. Application and API layer.
3. Database access layer.
4. Local database.
5. Desktop runtime.

### Architecture Overview

```text
                 WINDOWS DESKTOP
                       |
                    ELECTRON
                       |
                    NEXT.JS
                       |
              +--------+--------+
              |                 |
          FRONTEND           API ROUTES
              |                 |
              |            APPLICATION
              |              LOGIC
              |                 |
              +--------+--------+
                       |
                    PRISMA ORM
                       |
                    SQLITE DB
                       |
                 LOCAL STORAGE
```

### Frontend Layer

The frontend provides the user interface through which users interact with the application.

It is responsible for displaying application pages, collecting user input, and communicating with backend API endpoints.

### Backend and API Layer

Next.js API routes handle application requests and backend operations.

The API layer provides endpoints for areas including:

- Authentication.
- Product management.
- Product imports.
- Product images.
- Inventory management.
- Checkout.
- Sales.
- Returns.
- Reports and analytics.
- Application settings.
- Staff management.
- Backups.

### Database Layer

Prisma acts as the database access layer.

It communicates with SQLite and provides structured access to application records.

### Desktop Layer

Electron provides the desktop runtime.

It allows the Next.js application to be distributed as a standalone Windows application rather than requiring users to access it through a conventional web browser.

---

## Project Structure

The project is organized around the Next.js application, Prisma database resources, and Electron desktop packaging configuration.

A simplified representation:

```text
retail-pos/
│
├── app/
│   ├── dashboard/
│   ├── inventory/
│   ├── products/
│   ├── checkout/
│   ├── sales/
│   ├── returns/
│   ├── reports/
│   ├── login/
│   ├── recover/
│   ├── setup/
│   ├── settings/
│   ├── staff/
│   └── api/
│
├── prisma/
│   ├── schema.prisma
│   └── migrations/
│
├── electron/
│
├── public/
│
├── build/
│   └── icon.ico
│
├── scripts/
│
├── .env
├── package.json
├── package-lock.json
├── next.config.*
└── README.md
```

*Note: This is a simplified structural overview. Actual filenames and directories may differ depending on the current implementation.*

---

## Database Design

MiCO POS uses SQLite as its relational database.

Prisma ORM manages database interactions and provides the application's data access interface.

### Product Model

The Product model maintains the core information associated with retail products.

Important fields include:

| Field | Description |
|---|---|
| id | Unique product identifier |
| name | Product name |
| sku | Unique product SKU |
| barcode | Product barcode |
| category | Product category |
| unit | Product measurement or selling unit |
| sellingPrice | Product selling price |
| costPrice | Product cost price |
| stock | Available stock quantity |
| lowStockThreshold | Stock warning threshold |
| active | Product activation status |
| image | Product image filename |
| createdAt | Record creation timestamp |
| updatedAt | Last update timestamp |

Product prices are stored as integer values in pesewas to avoid floating-point precision problems when handling monetary values.

### Database Relationships

The Product model is associated with:

- Stock movements.
- Sales items.
- Product returns.

These relationships allow the application to maintain connections between product records and related retail transactions.

### Database Management

Prisma is responsible for:

- Database schema definition.
- Database client generation.
- Database migrations.
- Database queries.
- Relational data access.

The application uses Prisma migrations to manage database schema changes.

---

## Getting Started

### Prerequisites

Before running the project locally, ensure the following are installed:

- Node.js.
- npm.
- Git.
- A Windows, Linux, or macOS development environment.

For Windows desktop packaging, a Windows development environment is recommended.

### 1. Clone the Repository

```bash
git clone https://github.com/Myches/retail-pos.git
```

Replace the repository URL if the project is hosted under a different repository name.

### 2. Navigate to the Project

```bash
cd retail-pos
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the project root.

Example SQLite configuration:

```env
DATABASE_URL="file:./dev.db"
```

Use the database location and additional variables required by the current Prisma schema and application configuration.

### 5. Generate Prisma Client

```bash
npx prisma generate
```

### 6. Run Database Migrations

For a development database with existing migrations:

```bash
npx prisma migrate deploy
```

### 7. Start the Development Server

```bash
npm run dev
```

The application will typically be accessible at:

```text
http://localhost:3000
```

---

## Environment Configuration

The application uses environment variables to configure database connectivity and application behavior.

### Database Configuration

The main Prisma database variable is:

```env
DATABASE_URL="file:./dev.db"
```

For the packaged Windows application, database configuration is handled separately from the development database.

The production desktop application uses:

```text
RETAIL_POS_DATABASE_URL
```

Both `DATABASE_URL` and `RETAIL_POS_DATABASE_URL` are configured to point to the production database through the Electron startup process.

**Important:** Do not commit `.env` files containing sensitive information to version control.

---

## Running the Application

MiCO POS supports two primary execution environments.

### Development Environment

The development environment uses Next.js and Node.js.

```bash
npm run dev
```

This environment is intended for:

- Developing application features.
- Testing frontend components.
- Debugging API endpoints.
- Testing database operations.
- Validating application changes.

### Production Environment

The production environment uses the Next.js standalone output.

The application is prepared for packaging through Electron, which provides the Windows desktop execution environment.

The production build uses Webpack for Next.js compilation.

---

## Building for Production

The project uses Next.js standalone output to prepare the application for desktop packaging.

A typical Next.js production build command is:

```bash
npm run build
```

The production build is configured to generate standalone application output.

The desktop preparation process includes:

- Preparing Next.js standalone output.
- Copying required static assets.
- Copying public application resources.
- Including Prisma schema and migrations.
- Including required Prisma dependencies.
- Preparing the portable Python runtime.
- Including backup and recovery scripts.

The packaged application must retain the resources required for Prisma database access and migration execution.

---

## Windows Desktop Packaging

Electron is used to package MiCO POS into a standalone Windows application.

### Desktop Runtime

The application uses:

- Electron 45.2.3.
- Electron Builder 26.18.0.
- Windows x64 architecture.

### Packaging Process

The packaging process involves:

1. Building the Next.js application.
2. Preparing the standalone application directory.
3. Including static and public assets.
4. Including Prisma schema and migration files.
5. Preparing the Electron application.
6. Including the required database and backup dependencies.
7. Generating the Windows installer.

### Windows Installer

The generated installer is:

```text
MiCO POS Setup 1.0.0.exe
```

The installed desktop executable is:

```text
MiCO POS.exe
```

The installer provides a conventional Windows installation experience.

### Production Database Migration

During desktop application startup, Electron prepares the production database environment and executes Prisma migrations.

The production database is configured separately from the development database.

Migration execution uses:

```bash
prisma migrate deploy
```

Migration logs are written to:

```text
C:\ProgramData\RetailPOS\logs\migration.log
```

---

## Database and Data Storage

MiCO POS uses a local SQLite database for persistent application data.

The production database is stored separately from the development project directory.

### Production Database Location

```text
C:\ProgramData\RetailPOS\data\retail-pos.db
```

### Why Use ProgramData?

Windows ProgramData provides an application-level location for persistent data.

Separating the production database from the application installation directory helps ensure that business records are not tied to the application's installation files.

This is particularly important when updating or reinstalling the application.

### Development vs Production Database

| Environment | Database |
|---|---|
| Development | Local development SQLite database |
| Production | `C:\ProgramData\RetailPOS\data\retail-pos.db` |

The Electron application configures Prisma to use the production database path at runtime.

---

## Backup and Recovery

Database backup and recovery functionality is included as part of the desktop packaging process.

The packaged application includes:

- Portable Python runtime.
- Backup scripts.
- Backup listing functionality.
- Database restoration scripts.

The purpose of this functionality is to provide a way to preserve and recover application data independently of the application installation files.

### Important Data Protection Considerations

- Maintain regular database backups.
- Verify that backup files are being created successfully.
- Keep important backups separate from the primary database.
- Test database restoration periodically.
- Avoid manually modifying the production SQLite database.

---

## Security Considerations

Security is an important consideration for applications that manage business transactions and inventory records.

MiCO POS incorporates several security-related technologies and design considerations.

### Authentication

The application includes authentication-related pages and API endpoints.

### Database Security

The production SQLite database is stored in the Windows application data directory rather than the development source directory.

Access to the database should be restricted to authorized system users.

### Input Validation

Application inputs should be validated before being processed or stored.

### Sensitive Configuration

Environment variables should be used for sensitive configuration rather than hardcoding credentials in application source files.

### Production Deployment

For production distribution:

- Protect sensitive configuration.
- Keep application dependencies updated.
- Apply database migrations carefully.
- Restrict access to application data.
- Maintain reliable backup procedures.
- Test installer updates before distributing them.

---

## Troubleshooting

| Problem | Area to investigate |
|---|---|
| Application does not start | Electron startup configuration and application logs |
| Database connection failure | Database URL and SQLite file permissions |
| Migration failure | Prisma migrations and migration logs |
| Missing application assets | Next.js standalone and static asset preparation |
| Backup operation failure | Python runtime and backup scripts |
| Windows installation failure | Electron Builder configuration |
| Unexpected database behavior | Prisma schema and database integrity |

---

## Future Improvements

Potential areas for continued development include:

- More comprehensive sales analytics.
- Advanced inventory forecasting.
- Barcode scanner integration.
- Improved receipt generation and printing.
- Additional reporting capabilities.
- More advanced staff permissions.
- Enhanced backup scheduling and recovery validation.
- Automated application update management.
- Multi-device synchronization.
- Cloud-based backup options.

These are potential future enhancements and should not be interpreted as features already implemented.

---

## Project Information

| Property | Details |
|---|---|
| Project Name | MiCO POS |
| Application Type | Desktop Point-of-Sale System |
| Primary Platform | Windows |
| Architecture | Next.js + Electron |
| Frontend | React / Next.js |
| Backend | Next.js API Routes |
| Database | SQLite |
| ORM | Prisma |
| Desktop Framework | Electron |
| Installer | MiCO POS Setup 1.0.0.exe |
| Architecture Target | Windows x64 |

## Author

**Michael Andorful**

- GitHub: [Myches](https://github.com/Myches)
- Portfolio: [mikeandorful.netlify.app](https://mikeandorful.netlify.app)

---

## License

All rights reserved unless a separate license is provided in this repository.

---

**MiCO POS — Simplifying Retail Operations Through Software.**
