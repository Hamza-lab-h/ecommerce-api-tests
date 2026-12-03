E-Commerce API Test Suite (Learning Projekt)
API-Testautomatisierungsprojekt mit Postman und Newman auf Basis der DummyJSON API

Verwendete Tools
-Postman
-Newman
-Newman HTML Extra Reporter
-GitHub

Testbereiche

Product Tests

-Search Products
-Get Product Categories

User Test

-Get All Users
-Get User by ID
-Search User

Authentication Tests
-Successful Login
-Get Current User

Negative Tests

-Invalid Login
-Get Current User Without Token
-Get Current User With Invalid Token
-Get User by invalid ID
-Car by invalid ID

Cart Tests

-Get All Carts
-Get Cart By ID

Regression Tests

-Get All Products
-Search Products
-Get User By ID
-Successful Login
-Get Current User
-Get Cart By ID

Newman Ausführung
newman run ecommerce-api-tests.postman_collection.json -e ecommerce-api-tests.postman_environment.json

HTML Report
newman run ecommerce-api-tests.postman_collection.json -e ecommerce-api-tests.postman_environment.json -r cli,htmlextra --reporter-htmlextra-export reports/regression-report.html