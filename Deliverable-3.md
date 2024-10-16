# Deliverable 3: MVP
## 1. Architecture & Data
### 1.1. Deployment Diagram

![Deployment Diagram_ Inventech Analytics_Actualizado](https://github.com/user-attachments/assets/85b7c29e-f735-4fdf-b093-b3c23254b2bd)


We made some changes in this diagram, so it matches with the updated component diagram and data model.

### 1.2. Component Diagram

![image](https://github.com/user-attachments/assets/444a31d4-9667-4673-b11e-492d6e3e3c76)

We changed our design tool for making this updated diagram. We made some changes in component names so they match with the apps in our code (for example, we had to change Statistics for Analytics because it was a Django's reserved keyword). Also, we updated our interfaces names to match with the views' functions in the code.

### 1.3. Data Model

![image](https://github.com/user-attachments/assets/a3446e5d-2412-4df7-8748-1ceb16d216c0)

We updated the attributes in the different tables on our data models, so they include new attributes we needed in our development. Note: In the code we have used the User provided by Django, adding some attributes to it in our UserProfile model, that's why we have a foreign key in the code of UserProfile with the User of Django; we didn't add it to the model because it's internal from Django (just included the attributes we are sure of: username and password).

**Data dictionary:**

# 2. Corporate Image

**NOTE: The logo was vectorized so its quality could improve; that's why it appears with a black background, but in the product it appears with the official background color (#0F2030)**

## Logo
**Full logo:**

![image](https://github.com/user-attachments/assets/5415a134-05da-45b6-a854-01966578c627)

**Logotype:**

![inventech-logotype](https://github.com/user-attachments/assets/9fc55540-81bf-47fc-9f3d-ef47f406cd60)

## Color Palette

We created our color palette using adobe color wheel, resulting as shown below

![image](https://github.com/user-attachments/assets/b1895ca3-3d91-480a-a3a3-09613f074916)

According to this, we have selected two main complementary colors for our product's interfaces: #OF2030 as main color and #DBCCB4 as background color. But keeping a white background for the app in general.

## Product's Slogan

"Smart Solutions for a Smarter Inventory"

## Product's interfaces

Landing Page
![image](https://github.com/user-attachments/assets/2d2e42af-7530-4f1d-baf4-ac32cdfd38a8)

LogIn
![image](https://github.com/user-attachments/assets/24eca98d-dd5c-4647-8020-d69a4cccdf4e)

Home
![image](https://github.com/user-attachments/assets/4e5927a2-24d8-414f-a967-806355deea0b)

![image](https://github.com/user-attachments/assets/9a1f1d18-9aac-4e49-9c6b-506c13785511)

SignUp
![image](https://github.com/user-attachments/assets/9730889c-50ee-4658-85bb-d6be89ed685c)

Shipment Register (Forms Interfaces Example)
![image](https://github.com/user-attachments/assets/95447ffb-5b53-41e1-a570-030ac4fe3d0f)

## 3. Repository

In the code section of this repository, you can find the source code of the application, detailed commits made during development and a readme with instructions for using the application.

## 4. Video
