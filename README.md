MP0485 Employee Manager

A Java Swing desktop application for managing employee records stored in MySQL. It supports creating, listing, updating, and deleting employees through a graphical interface.
Features

    Add employees with name, age, email, department, and salary.
    View all stored employees.
    Update an employee by ID.
    Delete an employee by ID.
    Automatically create the MP0485_employee database and employees table.

Technology Stack

    Language: Java 22
    UI: Java Swing and NetBeans AbsoluteLayout
    Database: MySQL
    Build tool: Maven
    JDBC driver: MySQL Connector/J 8.0.33
    IDE integration: NetBeans Maven configuration

Project Structure
Text

src/main/
├── java/
│   ├── controller/
│   │   ├── Main.java          Application entry point
│   │   └── Controller.java    Coordinates views and persistence
│   ├── dao/
│   │   ├── Dao.java           Employee persistence contract
│   │   └── DaoImplJDBC.java   MySQL implementation
│   ├── model/
│   │   ├── Person.java        Shared personal fields
│   │   └── Employee.java      Employee-specific fields
│   └── view/
│       └── MainMenu.java      Swing graphical interface
└── resources/
    └── Resources/             Buttons and background images
pom.xml                         Maven configuration
nbactions.xml                   NetBeans run/debug configuration

Application Flow

Main.java launches MainMenu. The menu sends employee operations to Controller, which delegates persistence to DaoImplJDBC. The JDBC implementation creates and accesses the MySQL database, while Person and Employee represent the records used throughout the application.
Prerequisites

    JDK 22
    Maven
    MySQL Server running on localhost:3306

The database configuration is currently hard-coded in DaoImplJDBC.java:
Setting	Value
Host	localhost:3306
Database	MP0485_employee
User	root
Password	Empty
Run the Application
bash

git clone https://github.com/johanhenryAG/MP0485_RAs_EmployeeJA.git
cd MP0485_RAs_EmployeeJA
mvn clean compile
mvn exec:java -Dexec.mainClass=Controller.Main

The NetBeans launch configuration uses Controller.Main as the executable main class.
