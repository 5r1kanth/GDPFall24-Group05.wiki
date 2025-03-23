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

| **Test Case No** | **Feature Description** | **List of Functional Requirements** |  
|------------------|-------------------------|-------------------------------------|  
| TC 1.1 | Validate the user registration API for successful registration and proper error handling. | FR 11.1, 11.2 |  
| TC 2.1 | Validate the user login API for unsuccessful authentication and proper error handling. | FR 11.1, 11.2 |  
| TC 2.2 | Validate the user login API for successful authentication and proper error handling. | FR 11.1, 11.2 |  
| TC 3.1 | Validate the forgot password and reset password functionality, ensuring that users can securely reset their passwords. | FR 11.1, 11.2 |  
| TC 4.1 | Validate course retrieval, course enrollment, and fetching enrolled courses for students. | FR 1.1, 1.2, 2.1, 2.2 |  
| TC 5.1 | Validate the retrieval of course modules and lectures based on course and module IDs. | FR 1.1, 1.2, 2.1, 2.2, 3.1, 3.2, 3.3, 4.1, 4.2 |  
| TC 6.1 | Validate the retrieval of quizzes and their associated questions based on course and quiz IDs. | FR 1.3, 5.1, 5.2 | 
| TC 7.1 | Validate the retrieval of quizzes and their associated questions based on course and quiz IDs and student submits the quiz. | FR 1.3, 5.1, 5.2, 6.1, 6.2 | 
| TC 8.1 | Validate the API provides functionalities for managing courses, including adding, retrieving, and handling course enrollments. | FR 2.1, 2.2 | 
| TC 9.1 | Validate the API provides endpoints for adding, editing, deleting, and retrieving modules within courses, ensuring robust transaction handling and data integrity. | FR 2.2, 3.1, 3.2 |  
| TC 10.1 | Validate the correct functionality of adding, retrieving, updating, and deleting lectures in the system. | FR 2.1, 2.2, 3.1, 3.2, 3.3, 4.1, 4.2 | 
| TC 11.1 | Validate the functionality of adding, retrieving, updating, and deleting quiz and quiz questions. | FR 2.2, 3.1, 3.2 | 
| TC 12.1 | Validate the functionality of adding, retrieving, updating, and deleting assignments and submitted assignments. | FR 1.3, 2.1 |  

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

| Test Case No | Feature Description                                                                                   | Test Type | Responsible Person | Completed      | Test Case Sheet |
|--------------|--------------------------------------------------------------------------------------------------------|-----------|--------------------|----------------|-----------------|
| TC 1.1       | Validate the user registration API for successful registration and proper error handling.             | Unit      | Bharath            | March 7th 2025 |        [TC 1.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%201.1.xlsx)         |
| TC 2.1       | Validate the user login API for unsuccessful authentication and proper error handling.               | Unit      | Bharath            | March 7th 2025 |        [TC 2.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%202.1.xlsx)         |
| TC 2.2       | Validate the user login API for successful authentication and proper error handling.                 | Unit      | Priyanka           | March 9th 2025 |        [TC 2.2](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%202.2.xlsx)         |
| TC 3.1       | Validate the forgot password and reset password functionality, ensuring that users can securely reset their passwords. | Unit      | Priyanka           | March 9th 2025 |        [TC 3.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%203.1.xlsx)         |
| TC 4.1       | Validate course retrieval, course enrollment, and fetching enrolled courses for students.             | Unit      | Viplav             | March 31st 2025|         [TC 4.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%204.1.xlsx)        |
| TC 5.1       | Validate the retrieval of course modules and lectures based on course and module IDs.                 | Unit      | Viplav             | March 31st 2025|         [TC 5.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%205.1.xlsx)        |
| TC 6.1       | Validate the retrieval of quizzes and their associated questions based on course and quiz IDs.        | Unit      | Viplav             | March 31st 2025|         [TC 6.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%206.1.xlsx)        |
| TC 7.1       | Validate the retrieval of quizzes and their associated questions based on course and quiz IDs and student submits the quiz. | Unit      | Charan             | March 7th 2025 |       [TC 7.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%207.1.xlsx)          |
| TC 8.1       | Validate the API provides functionalities for managing courses, including adding, retrieving, and handling course enrollments. | Unit      | Charan             | March 7th 2025 |        [TC 8.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%208.1.xlsx)         |
| TC 9.1       | Validate the API provides endpoints for adding, editing, deleting, and retrieving modules within courses, ensuring robust transaction handling and data integrity. | Unit      | Charan             | March 7th 2025 |         [TC 9.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%209.1.xlsx)        |
| TC 10.1      | Validate the correct functionality of adding, retrieving, updating, and deleting lectures in the system. | Unit      | Srikanth           | March 16th 2025|        [TC 10.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%2010.1.xlsx)         |
| TC 11.1      | Validate the functionality of adding, retrieving, updating, and deleting quiz and quiz questions.      | Unit      | Srikanth           | March 16th 2025|         [TC 11.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%2011.1.xlsx)        |
| TC 12.1      | Validate the functionality of adding, retrieving, updating, and deleting assignments and submitted assignments. | Unit      | Srikanth           | March 16th 2025|       [TC 12.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%2012.1.xlsx)          |


