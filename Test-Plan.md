# Online Learning Platform - Test Plan

## 1. Introduction

### 1.1 Purpose of the Document  
This document outlines the testing strategy for the Online Learning Platform. Its goal is to validate functionality, performance, usability, and real-time synchronization of core features. The plan ensures the application operates correctly under various scenarios, including edge cases, error handling, and high availability.  

### 1.2 Summary of the Goals of the Test Plan  
The test plan aims to:  
- Validate core functionalities such as user authentication, course management, video streaming, course creation, and quiz creation.  
- Ensure backend and frontend components perform as expected, handling valid and invalid inputs correctly.  
- Verify feature integration while maintaining data integrity, security, and high availability.  
- Test real-time data updates and high availability mechanisms.  

### 1.3 Constraints  
- The testing primarily focuses on **unit testing**.  

### 1.4 References  
- [**Project Charter (Iteration 1)**](https://github.com/5r1kanth/Chaduvuko/wiki/Project-Charter-(Iteration-1))  
- [**Functional Requirements List**](https://github.com/5r1kanth/GDPFall24-Group05/wiki/Functional-Requirements-List-%E2%80%90-Final)  

## 2. Features  

### 2.1 Features to be Tested  

| **Feature Description** | **List of Functional Requirements** |  
|-------------------------|------------------------------------|  
| Validate the user registration API for successful registration and proper error handling. | FR 11.1, 11.2 |  
| Validate the user login API for successful authentication and proper error handling. | FR 11.1, 11.2 |  
| Validate the forgot password and reset password functionality, ensuring that users can securely reset their passwords. | FR 11.1, 11.2 |  
| Validate course retrieval, course enrollment, and fetching enrolled courses for students. | FR 1.1, 2.1, 2.2 |  
| Validate the retrieval of course modules and lectures based on course and module IDs. | FR 3.2, 4.2, 2.2 |  
| Validate the retrieval of quizzes and their associated questions based on course and quiz IDs. | FR 1.3, 5.1, 2.2 |  
| Validate the API provides functionalities for managing courses, including adding, retrieving, and handling course enrollments. | FR 1.3, 5.1, 2.1 | 
| Validate the functionality of adding, retrieving, updating, and deleting assignments and submitted assignments. | FR 1.3, 2.1 | 
| Validate the functionality of adding, retrieving, updating, and deleting quiz and quiz questions. | FR 1.3, 2.1, 5.1 | 
| Validate the correct functionality of adding, retrieving, updating, and deleting lectures in the system. | FR 1.3, 3.1, 2.1 |  

### 2.2 Features Not to be Tested  

| **Feature Description** | **List of Functional Requirements** | **Rationale** |  
|-------------------------|------------------------------------|-------------|  
| UI/UX Design | N/A | Requires visual validation. |  
| Progress Tracking | 10 | Requires visual validation. |  


## 3. Approach  
Describe the approach for unit testing, integration testing, and how different components will be validated.  

### 3.1. Tools  

- **Postman**: Using Postman for testing API components.
- **Jest**: Unit testing framework for React Native components.  

### 3.2 Methods
- **Unit Testing**: Using jest framework for testing backend and frontend components in online learning platform. Postman is used for testing API components.

## 4. Test Deliverables
For each functional requirement, the following will be created:
* ### Test Cases.
  * ### General Cases: Typical use cases to validate core functionality.
  * ### Error Cases: Handling invalid inputs.
* ### How it is tested:
  * Unit testing using jest and postman.
* ### Pass/ Fail Criteria

### 4.1 User Authentication

| Requirement | Test Case Description                     | Test Type | Person Responsible | Completed |
|-------------|-------------------------------------------|-----------|--------------------|-----------|
| FR 11.1     | System authenticates correct credentials  | Unit      |                    |           |
| FR 11.1     | System warns on invalid credentials       | Unit      |                    |           |
| FR 11.1     | User update for password reset           | Unit      |                    |           |
| FR 11.1     | User sign in/sign out                    | Unit      |                    |           |


### 4.2 Course Creation and Course Management
| Requirement | Test Case Description  | Test Type | Person Responsible | Completed |
|------------|------------------------|-----------|--------------------|-----------|
| FR 1.1     | Test Create Course     | Unit      |                    |           |
| FR 2.1     | Test Update Course     | Unit      |                    |           |
| FR 1.3     | Test Delete Course     | Unit      |                    |           |


### 4.3 Video Streaming

| Requirement  | Test Case Description               | Test Type | Person Responsible | Completed |
|-------------|-------------------------------------|-----------|--------------------|-----------|
| FR 2.2, 1.1 | Test creating lectures, quizzes    | Unit      |                    |           |
| FR 2.1      | Test updating lectures, quizzes    | Unit      |                    |           |
| FR 2.1      | Test deleting lectures, quizzes    | Unit      |                    |           |


### 4.4 Quizzes

| Requirement | Test Case Description  | Test Type | Person Responsible | Completed |
|-------------|------------------------|-----------|--------------------|-----------|
| FR 5.1      | Test quiz creation      | Unit      |                    |           |
| FR 2.1      | Test quiz update        | Unit      |                    |           |
| FR 2.1      | Test quiz deletion      | Unit      |                    |           |










