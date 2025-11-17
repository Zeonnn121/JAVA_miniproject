# Digital Pass Application - Setup Guide

## Prerequisites

Your system needs the following software installed to run this application:

### 1. Java Development Kit (JDK)
- **Version Required:** JDK 17 or newer (JDK 21 LTS recommended)
- **Download:** https://adoptium.net/ or https://www.oracle.com/java/technologies/downloads/
- **Why:** The application is compiled with Java 21 features

**Verify Installation:**
```bash
java -version
```

---

### 2. Apache Maven
- **Version Required:** Maven 3.6.3 or newer (3.9.x recommended)
- **Download:** https://maven.apache.org/download.cgi
- **Why:** To build the project and download dependencies (JavaFX, PostgreSQL driver, Lombok)

**Verify Installation:**
```bash
mvn -version
```

---

### 3. PostgreSQL Database
- **Version Required:** PostgreSQL 12 or newer (15+ recommended)
- **Download:** https://www.postgresql.org/download/

**Required Configuration:**
- Database name: `pass`
- Username: `postgres`
- Password: `2806`
- Port: `5432` (default)
- Host: `localhost`

**Verify Installation:**
```bash
psql --version
```

---

## Installation & Setup

### Step 1: Install PostgreSQL
1. Download and install PostgreSQL from the official website
2. During installation, set the password for the `postgres` user to `2806`
3. Keep the default port `5432`

### Step 2: Create Database
Open your terminal/command prompt and run:

```bash
# Connect to PostgreSQL
psql -U postgres

# Create the database
CREATE DATABASE pass;

# Exit psql
\q
```

### Step 3: Import Database Schema
Navigate to the project directory and import the schema:

```bash
# Import schema to create tables
psql -U postgres -d pass -f src/main/resources/schema.sql

# (Optional) Import sample data for testing
psql -U postgres -d pass -f src/main/resources/sample_data.sql
```

### Step 4: Build and Run the Application
In the project root directory, run:

```bash
# Clean build and run
mvn clean javafx:run
```

Or simply double-click `run.bat` (Windows only)

---

## Troubleshooting

### Database Connection Issues
If you encounter database connection errors, check the following in `src/main/java/digi_pass/dao/DBConnection.java`:

```java
private static final String URL = "jdbc:postgresql://localhost:5432/pass";
private static final String USER = "postgres";
private static final String PASSWORD = "2806";
```

Update these values to match your PostgreSQL configuration.

### Maven Not Found
If Maven is not recognized:
1. Ensure Maven is properly installed
2. Add Maven's `bin` directory to your system PATH
3. Restart your terminal/command prompt

### JavaFX Issues
The project uses JavaFX 21.0.2, which is automatically downloaded by Maven. If you encounter JavaFX-related errors:
1. Ensure you're using JDK 17 or newer
2. Run `mvn clean install` to re-download dependencies

---

## Project Structure

```
digital_pass/
├── src/
│   ├── main/
│   │   ├── java/digi_pass/
│   │   │   ├── DigitalPassFXApp.java (Main application)
│   │   │   ├── components/ (User, Pass models)
│   │   │   ├── dao/ (Database access layer)
│   │   │   ├── services/ (Business logic)
│   │   │   └── ui/ (JavaFX scenes)
│   │   └── resources/
│   │       ├── schema.sql (Database schema)
│   │       └── sample_data.sql (Test data)
│   └── test/
├── pom.xml (Maven configuration)
└── README.md (This file)
```

---

## Dependencies

This project uses the following libraries:
- **JavaFX 21.0.2** - GUI framework
- **PostgreSQL JDBC Driver 42.7.3** - Database connectivity
- **Lombok 1.18.32** - Code generation (annotations)

All dependencies are automatically managed by Maven.

---

## Quick Start Summary

```bash
# 1. Verify Java installation
java -version

# 2. Verify Maven installation
mvn -version

# 3. Create PostgreSQL database
psql -U postgres -c "CREATE DATABASE pass;"

# 4. Import database schema
psql -U postgres -d pass -f src/main/resources/schema.sql

# 5. Run the application
mvn clean javafx:run
```

---

## Support

For issues or questions about the application setup, please check:
1. All prerequisites are installed with correct versions
2. PostgreSQL is running and accessible
3. Database credentials match the configuration
4. Maven can download dependencies (check internet connection)

---

**Version:** 1.0-SNAPSHOT  
**Last Updated:** November 2025
