# 🧩 Flexisaf Task 5 – Database Migration with Flyway

This task demonstrates how to implement database migration using Flyway in a Spring Boot project.

## ⚙ What Was Done
- Added Flyway dependency in pom.xml
- Configured Flyway in application.properties
- Created migration script V1__create_books_table.sql
- Verified that Flyway automatically creates the table on application startup

## 🧱 Table Created
*books*
- id  
- title  
- author  
- isbn  
- category  
- published_date  
- total_copies  
- available_copies  
- description  
- status  
- created_at  
- updated_at  

## 🏁 How to Run
1. Clone this repository.  
2. Configure PostgreSQL credentials in application.properties.  
3. Run:
   ```bash
   mvn spring-boot:run
4.	Check PostgreSQL to see the books table created automatically by Flyway.


## 👨‍💻 Author

## Edeye Emmanuel
