# 1.1. Purpose

Many people do not find the ideal place to leave their pets when they are unable to care for them, in some cases they take risks with people who do not provide them with any kind of security. the purpose of our software product is to connect people with these kinds of problems with someone who can help them take care of their pets.

# 1.2. Scope
### **a) Identifying the software product**
The software product to be produced is named "Pet Services".


### **b) What will the software product do**. 
Is a web application to connect people who have pets and will not be available to take care of them, with people who can and want to take care of them, including services such as those provided by day care centers. Providing a safe and practical solution to ensure the welfare of pets. The platform will allow pet owners to post their pet care needs, specifying the type of pet, care requirements, duration, and any special instructions. On the other side, caregivers can create profiles, indicating their availability, experience, and preferences for the types of pets they can take care of.

**User Registration**: Will allow users to create individual profiles as "Caretakers" and "Pet Owners". Users will be required to provide information about themselves and their pets.
**Caretakers Search**: Pet owners will be able to search for available caregivers based on location, availability and preferences.
**Posting Requests**: Pet owners will be allowed to post requests for temporary care, specifying dates, duration and details about the pet. They may also include special requirements, such as medical or dietary needs.
**Ratings and Reviews**: Pet owners will be able to rate and leave reviews about the foster care experience, which will help build trust among users and ensure quality of service.
**Payment gateway**: function to manage payments between Caretakers and pet owners, facilitating secure money transactions.

### **c)  Software being specified**.

**Safety**: Pet owners will be able to review profiles, ratings and reviews of potential Caretakers, helping safely choosing the right caregiver.
**Flexibility**: Both pet owners and caregivers will be able to find care solutions that fit their specific schedules and needs.
**Pet Welfare**: Ensure that pets receive proper care and attention during their owners' absence, avoiding the stress and anxiety they may experience in certain environments.

### **d) Higher-level specifications**

The platform will meet the stated requirements in terms of key functionalities, user interactions, data security, and ease of use, ensuring that the application meets the expectations and needs of the users.

# 1.3. Product Overview
##  1.3.1. Product perspective
### **a) System Interfaces:**
The system interfaces with the database to store and retrieve information related to user profiles, care requests, messages and reviews. it also interfaces with a geopositioning service to locate Petowners and Caretakers. In addition, it interfaces with payment services to process transactions.

### **b) User Interfaces:**

Caretakers create profiles and can respond to requests, communicate with pet owners and manage their availability. Petowners also have profiles, post care requests and special requests, and communicate with caretakers. All users interact with the system through an user-friendly and intuitive user interface. 

### **c) Hardware Interfaces:**
Users access the platform through all devices using modern web browsers.

### **d) Software Interfaces:**
The software consists of web components implemented using technologies such as HTMl and django using python.


### **e) Communications Interfaces:**

Standard communication protocols such as HTTP and HTTPS will be used to transmit data between the web server and user devices.

### **f) Memory:**
The system uses memory to cache relevant information, such as user profiles and recent messages, to improve the efficiency of the platform.

### **g) Operations:**
Operations that users can perform include creating and editing profiles, searching and posting care requests based on locaation, sending and receiving messages, and rating experiences. In addition, the system executes data processing operations, such as matching requests with caregivers and recording payment transactions.

### **h) Site Adaptation Requirements:**
The platform can be accessible from different devices and locations. ensuring that the user interface will work properly on various web browsers and will adapt to different screen sizes.

## **1.3.2. Product functions**
### **Capabilities**

**CareTaker and PetOwner Registration:**  users will be allowed to create accounts and build detailed profiles as pet owners or CareTaker. they will be asked to provide information about themselves, their pets and their preferences, in addition the user has to be enable our website to use their location in order to correctly suggest our services.

** Posting Care Requests: ** Pet owners can create requests for temporary care, specifying dates, duration, and special requirements for their pets. 

**Matching :**  an algorithm to match care requests with available caregivers based on factors like location, availability, pet preferences, and user reviews will be used.

** Searching Requests :** Caregivers can search and view these requests based on location, availability, and other criteria.

** Comments and suggestions :** both caregivers and pet owners will be able to leave comments, complaints, suggestions, rate and write reviews about their experiences with each other, building a reputation system that builds trust within the community.

**Payment : ** the system handles secure payment transactions between pet owners and caregivers, using an existing payment gateway.

### **Conditions**

**Connectivity :**  An active internet connection will be required for users to access and interact with the platform.

### **constraints**

Care quality :  As a software product it cannot guarantee the quality of care provided by caregivers.
Geographic Scope: The effectiveness of the product strongly depends on the amount of users within a specific geographical area. Matching might be challenging when it comes to areas with a small concentration of users.

## **1.3.3. User characteristics **
Characteristics such as educational level, level of knowledge or experience are not relevant when it comes to our potential users. The target group for this product is divided in two, the first group are pet owners, these are people who have pets but for some reason can not take care of them temporarily so they are looking for someone else to take care of their pets, and the other group is made up of people with adequate time and space who are able to take care of other people's pets temporarily and with a remuneration.

## **1.3.4. Limitations**
 
### **a) Regulatory Policies:**
The platform must follow to local regulations related to data privacy, user rights, and financial transactions depending on the location that it is being used. 

### **b) Hardware Limitations:**
The platform's should be able to work in a wide range of devices, from modern smartphones to older computers, considering factors such as screen sizes, processing power, and memory limitations.

### **c) Interfaces to Other Applications:**
The platform will integrate with external services such as payment gateways, mapping services for location data, and communication APIs for messaging.

### **d) Parallel Operation:**
The system will support simultaneous usage by multiple users, both pet owners and caregivers, without altering performance.

### **e) Audit Functions:**
This aids in accountability. Implementing audit trails and logs is essential to track user interactions, transactions, and any modifications made to profiles or communication. 

### **f) Control Functions:**
Admin controls are necessary to manage and monitor the platform, and resolving conflicts between users, including user management, and content moderation.

### **g) Signal Handshake Protocols:**
If real-time interactions are present, such as messaging, proper signal handshake protocols should be used to ensure the reliable exchange of data between users and the platform.

### **h) Quality Requirements:**
The platform should meet defined quality standards in terms of reliability, availability, and responsiveness. It must be designed to minimize downtime and provide a seamless user experience.

### **i) Criticality of the Application:**
While not a life-critical system, the platform's criticality lies in providing trustworthy care arrangements for pets. It should be designed to prevent failures that might negatively impact the well-being of the animals.

### **j) Safety and Security Considerations:**
The platform must have measures in place to prevent malicious actions and fraud and employ  encryptoion for user data, secure authentication mechanisms, and user data compartmentalization to prevent unauthorized access. Additionally,

### **k) Physical/Mental Considerations:**
The platform's should adhere to web accessibility guidelines to ensure equitable access for everyone.

## **1.4. Definitions**
### CareTakers : people who are going to take care of pets
### PetOwners : people who own pets