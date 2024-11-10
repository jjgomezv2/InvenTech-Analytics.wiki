# Deliverable 4: PMV + Documentation
## 1. Project requirements

| Requirement ID | Requirement | Developed (Yes/No) |
|-----------|-----------|-----------|
| R1S1    | The system shall provide the user with the ability to consult the location of a product in the warehouse.   | Yes (removed)   |
| R2S1    | The system shall display the available amount of the products updating it each time units of that product enter and leave the warehouse.   | Yes   |
| R1S3    | The system shall provide employees with the ability to log in into their accounts, if and only if, they had been created before; not giving access when fields are filled incorrectly.    | Yes    |
| R1S2    | The system shall provide employees with the ability to register the entry of products, whether it's a new product or new units of an existing one.   | Yes   |
| R2S2    | The system shall provide employees with the ability to register the takeout of products, reducing the units available of that product.   | Yes   |
| R2S3    | The system shall provide company's administrators with the ability to sign up their employee's accounts, if and only if, the sign up fields are filled correctly.   | Yes   |
| R3S2    | If the user is going to take out a product, then the system should prioritize the dispatch of the product using the FIFO method based on their expiration dates; verifying that the product that is taken out is the closest to expiration.   | Yes   |
| R3S1    | The system should notify the non-stock or low quantity of a product in the warehouse.   | Yes   |
| R4S1    | The system shall suggest the handling of the product based on the food category given to it.   | Yes   |
| R5S1    | The system should display an image of the products if and only if there is an image stored of it.   | Yes   |
| R3S3    | The system should display selling suggestions based on analytics of the stored data.   | Yes   |
| R4S3    | The system should collect data to create graphics with important information about the products and operations.   | Yes   |
| R5S3    | If the user is going to dispatch a product, then the system should provide the user with the ability to register the dispatch information of products.   | Yes   |
| R4S2    | The system should notify the expiration of products in the warehouse.   | Yes   |
| R5S2    | While a user is registering a new product, the system could estimate a suggested price for the product using AI.   | Yes   |
| R1S4    | The system could generate a QR Code that contains the information of the product.   | No   |
| R2S4    | The system could provide the user with the ability to register the information of the suppliers of a company.   | No   |
| R3S4    | If the user is going to dispatch a product, then the system could be able to redirect towards the web page of a chosen shipping company for the user to finish the dispatch manually.   | No   |

## 2. Infographic
![Inventech Info](https://github.com/user-attachments/assets/3977b14e-34d0-4b36-87f6-4d54ca6d614e)

## 3. System design
### 3.1 Deployment View
**Changes:** We have deleted a library that was not being used and the Suppliers table based on the data model changes.

![image](https://github.com/user-attachments/assets/2c01992d-be31-43fd-85bd-a7c932b8df06)
### 3.2 Implementation View
![image](https://github.com/user-attachments/assets/444a31d4-9667-4673-b11e-492d6e3e3c76)
### 3.3 Data Model
**Changes:** We have deleted the Suppliers table from the data model, as it is no longer used in the implementation.

![image](https://github.com/user-attachments/assets/9df81418-b16e-4f60-9edb-95c0fa73f6fa)

