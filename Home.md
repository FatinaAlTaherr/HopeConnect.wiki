## Welcome to the HopeConnect Project Wiki 💜

![d7a25536eec44c0c93d84b49c18b65a1_LE_upscale_balanced_x4](https://github.com/user-attachments/assets/b95f1f00-4604-43a4-b5f7-970402138e26)


### 💜 Overview
HopeConnect is a platform dedicated to empowering orphanages, sponsors, and volunteers by simplifying and enhancing the management of orphan care activities. The project fosters transparency, accountability, and collaboration through technology, providing a centralized space for user management, sponsorship, resource tracking, and community engagement.
<br>
<br>


### 💜 Core Features
1. **User Management**: Streamlined onboarding and role-based access control for admins, sponsors, and orphanage staff.
2. **Orphanage & Orphan Records**: Comprehensive database of orphanages and their respective children, including personal, educational, and medical information.
3. **Sponsorship Management**: Sponsors can view, select, and track the progress of orphans they support.
4. **Donation Tracking**: Secure, transparent tracking of donations, with history logs and usage details.
5. **Volunteer Coordination**: Tools to manage volunteer activities, schedules, and communication.
6. **Partnership and Events**: Organize, manage, and collaborate on events involving children, staff, and volunteers.

<br>

### 💜 Additional Features
1. **Real-time Chat System**: Two-way communication between sponsors, staff, and volunteers allows efficient collaboration. Each group has its own dedicated chat channel per event.
2. **External APIs**:
   - **OpenCage Geocoding API**: Converts addresses into geographic coordinates to calculate the distance between volunteers and service request locations.
   - **OpenAI ChatGPT API**: Generates detailed and compassionate orphan reports based on their personal and medical data.
   - **JavaMailSender (Spring)**: Sends verification and notification emails to donors, partners, and orphanage owners.
   - **Stripe API**: Manages secure donation payments for emergency campaigns and long-term sponsorships.


<br>


<br>

### 💜 UML Diagram
![image](https://github.com/user-attachments/assets/16455e28-1623-4da0-a2ac-7fdb4fa2678f)
- 📝 For higher resolution, download the UML file from <a href="https://drive.google.com/file/d/1aQqsH-hmJCCRnNY-emhCHqvTrsRAz6Yh/view?usp=sharing">Here!</a>
<br>


### 💜 Project Architecture
HopeConnect is built using a modular and layered architecture to ensure scalability and clean separation of concerns. The main components are:

- **Backend**: Built using **Spring Boot**, delivering RESTful APIs to manage all core logic and data.
- **Database**: Uses **MySQL**, providing a reliable and scalable relational database for secure data storage.
- **Messaging**: Real-time messaging is powered by **RabbitMQ**, ensuring asynchronous and event-driven communication.
- **External APIs**: Integrates several third-party services to enhance functionality:

<br>

### 💜 Why SpringBoot?

Spring Boot accelerates backend development by offering **auto-configuration**, eliminating the need for excessive setup. It supports **embedded servers**, making deployment straightforward. Combined with **Spring libraries** for security, data access, and messaging, Spring Boot is ideal for building modular and scalable applications like HopeConnect.

A **Layered Architecture** is used:
- **Controller Layer** – manages HTTP requests.
- **Service Layer** – handles business logic.
- **Repository Layer** – interfaces with the database.
- **Model/DTO Layers** – represent and transfer data.
This structure enhances maintainability, testability, and scalability.

<br>

### 💜 Motivation for Technology Choices
- **RabbitMQ**: Chosen for reliable, asynchronous communication — ideal for the internal chat system.
- **MySQL**: A widely-used, relational DBMS that is reliable, performant, and easy to manage in both local and cloud environments.

<br>

### 💜 File Structure
&nbsp;
![FileStructure](https://github.com/user-attachments/assets/cc8689f6-874f-4828-83db-92d3d99e026b)




1. **Root Directory**:
    - `pom.xml`: The Maven Project Object Model file, which includes project dependencies, plugins, and build configurations.
    - `.gitignore`: Specifies files and directories that should be ignored by Git.
    - `README.md`: An overview and instructions for the project.
    - `.idea`, `.mvn`, `mvnw`, `mvnw.cmd`,`GT.iml`: These files are associated with the IDE (IntelliJ IDEA) and Maven wrapper for project configuration.

2. **src/main/java/com/HopeConnect/HC**:
    - **controllers**: Handles HTTP requests and API routing.
    - **DTO**: Used for data transfer between layers.
    - **exceptions**: Centralized error handling.
    - **models**: Entity classes for orphans, users, orphanages, donations, etc.
    - **repositories**: Spring Data JPA interfaces.
    - **security.config**: Authentication, authorization, and RabbitMQ config.
    - **services**: Business logic for each feature.
    - **Views**: Dynamic content rendering based on user roles.
    - **HCApplication**: Main entry point.

   **Note**: Each directory is further divided into subdirectories for each feature of the application, furthermore each subdirectory contains specific 
   classes to that feature, as shown in _figure(2)_.


3. **src/main/resources**:
    - `application.properties`: DB configs, security, RabbitMQ settings, etc.

5. **target**: Build artifacts and compiled classes.

6. **Images and Miscellaneous Files**:
    - Images, media files, and documentation files for use in frontend or README.

This structure ensures a clear separation of concerns, making the project modular, maintainable, and scalable. Each directory has a specific role, aligning with Java and Spring Boot development best practices, and is further divided into subdirectories for each feature of the application, promoting better organization and easier management of the codebase. 

<br>

### 💜 API Documentation
API is fully documented and accessible via Postman. Visit the following link once the backend server is running: <a href="https://documenter.getpostman.com/view/44572932/2sB2qXmieF"><strong>API documentation</strong></a>. This documentation includes details about all available endpoints, request parameters, response formats, and example requests and responses.

<br>

### 💜 Demo
🎥 Click here to view the demo <a href="https://drive.google.com/drive/folders/1LyokC9eNca8NyRJh9_TSpe-shNucJylG?usp=sharing">🚀 View Demo</a> .





<br>
<br>
<br>
Thank you for supporting HopeConnect and helping us build a better, more connected future for children in need.
💜 Together, we bring hope.

