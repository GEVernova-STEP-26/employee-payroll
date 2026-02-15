# Employee Payroll API

REST API for managing employee payroll records using Spring Boot and postgresSQL.

## API Endpoints

# Get all employees
GET /employeepayrollservice/get

# Get employee by ID
GET /employeepayrollservice/get/{id}

# Create employee
POST /employeepayrollservice/create
Body: {"name": "John", "salary": 5000}

# Update employee
PUT /employeepayrollservice/update/{id}
Body: {"name": "John Updated", "salary": 6000}

# Delete employee
DELETE /employeepayrollservice/delete/{id}

## Features

 CRUD operations  
 Input validation  
 Error handling
