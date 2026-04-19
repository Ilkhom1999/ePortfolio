# Enhancement Three: Databases

## Artifact Description
The artifact selected for this enhancement is the Java-based Inventory Management System that uses a SQLite database for data persistence. This artifact was originally created earlier in the program as a basic CRUD application. The system allows users to store and manage product data including product ID, name, quantity, price, and category.

## Justification for Inclusion
I selected this artifact because it provides a strong opportunity to demonstrate database development skills, especially improving security, data integrity, and system design. As a future backend software engineer, working with databases is a core responsibility and this artifact directly aligns with my career goals.

## Enhancements Made
- Replaced SQL string concatenation with prepared statements
- Added validation before database operations
- Added constraints such as non-null fields and non-negative checks
- Introduced a DAO layer to separate database logic from business logic
- Improved exception handling and connection management

## Course Outcomes
This enhancement demonstrates progress in designing and evaluating computing solutions, applying software engineering and database best practices, and developing a security mindset.

## Reflection
I gained a deeper understanding of the importance of database security and proper system design. A key lesson was that a working system is not necessarily a secure or scalable system. Refactoring to a DAO structure while preserving functionality was the main challenge.
