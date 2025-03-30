# Online Learning Platform  

## 1. Overview  
The Online Learning Platform is designed to provide users with access to a variety of online courses, complete with video lectures, quizzes, assignments, and certificates of completion.  

### Features:  
- Create and manage profiles.  
- Browse and enroll in courses.  
- Access course materials, including videos, images, and assignments.  
- Complete quizzes and earn certificates.  

## 2. Installation  

### Prerequisites  
Before starting, ensure the following software is installed:  
1. **Node.js**: Download and install from the official Node.js website.  
2. **MySQL**: Install MySQL and set up a local or remote database instance.  
3. **IDE**: Use an Integrated Development Environment (IDE) like Visual Studio Code or Atom Editor for running the code.  

### Project Setup  
1. Clone the project repository from GitHub:  
   .git clone [repository-url](https://github.com/5r1kanth/GDPFall24-Group05)

2. Navigate to the project directory:
   ```bash
   cd online-learning-platform

3. Install dependencies:
   ```bash
   npm install

4. Create a .env file in the root directory to store environment variables.

### Database Configuration  

1. Open MySQL Workbench or Command-Line Interface  
2. Create a New Database  
   Run the following SQL command to create the database:  

   ```sql
   CREATE DATABASE online_learning_platform;
3. Sql Query to create necessary tables:
   ```sql
    CREATE TABLE IF NOT EXISTS Users (
    UserID INT AUTO_INCREMENT PRIMARY KEY,
    Username VARCHAR(50) UNIQUE NOT NULL,
    Password VARCHAR(255),
    Email VARCHAR(255) UNIQUE NOT NULL,
    Role ENUM('Instructor', 'Student') NOT NULL,
    Name VARCHAR(100) NOT NULL,
    Bio VARCHAR(255),
    ProfilePicture BLOB );

4. Courses Table
   ```sql
    CREATE TABLE IF NOT EXISTS Courses (
    CourseID INT AUTO_INCREMENT PRIMARY KEY,
    Title VARCHAR(200) NOT NULL,
    Description VARCHAR(255),
    Category VARCHAR(100),
    UserID INT,
    Language VARCHAR(10),
    Thumbnail BLOB,
    CreationDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    LastUpdatedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE    CURRENT_TIMESTAMP,
    Progress DECIMAL(5,2),
    FOREIGN KEY (UserID) REFERENCES Users(UserID));

5. Modules Table
   ```sql
    CREATE TABLE IF NOT EXISTS Modules (
    ModuleID INT AUTO_INCREMENT PRIMARY KEY,
    CourseID INT,
    Title VARCHAR(200) NOT NULL,
    Description VARCHAR(255),
    `Order` INT,
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID));

6. Lectures Table
   ```sql
    CREATE TABLE IF NOT EXISTS Lectures (
    LectureID INT AUTO_INCREMENT PRIMARY KEY,
    ModuleID INT,
    Title VARCHAR(200) NOT NULL,
    DownloadableMaterialsURL VARCHAR(255),
    `Order` INT,
    FOREIGN KEY (ModuleID) REFERENCES Modules(ModuleID));

7. Videos Table
   ```sql
    CREATE TABLE IF NOT EXISTS Videos (
    VideoID INT AUTO_INCREMENT PRIMARY KEY,
    LectureID INT,
    VideoURL VARCHAR(255) NOT NULL,
    Duration INT,
    DRMProtected BOOLEAN,
    FOREIGN KEY (LectureID) REFERENCES Lectures(LectureID));

8. Quizzes Table
   ```sql
    CREATE TABLE IF NOT EXISTS Quizzes (
    QuizID INT AUTO_INCREMENT PRIMARY KEY,
    CourseID INT,
    Title VARCHAR(200) NOT NULL,
    Description VARCHAR(255),
    TotalPoints INT,
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID));

9. QuizQuestions Table
   ```sql
    CREATE TABLE IF NOT EXISTS QuizQuestions (
    QuestionID INT AUTO_INCREMENT PRIMARY KEY,
    QuizID INT,
    QuestionText VARCHAR(255),
    QuestionType ENUM('Multiple Choice', 'True/False'),
    CorrectAnswer VARCHAR(255),
    FOREIGN KEY (QuizID) REFERENCES Quizzes(QuizID));

10. Enrollments Table
    ```sql
    CREATE TABLE IF NOT EXISTS Enrollments (
    EnrollmentID INT AUTO_INCREMENT PRIMARY KEY,
    UserID INT,
    CourseID INT,
    EnrollmentDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (UserID) REFERENCES Users(UserID),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID));

11. Certificates Table
    ```sql
    CREATE TABLE IF NOT EXISTS Certificates (
    CertificateID INT AUTO_INCREMENT PRIMARY KEY,
    UserID INT,
    CourseID INT,
    IssueDate DATE,
    CertificateURL VARCHAR(255),
    FOREIGN KEY (UserID) REFERENCES Users(UserID),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID));


## Cloudinary API Setup  

Cloudinary is used to store user profile images and course-related resources such as materials, assignments, and images.  

### Steps to Set Up Cloudinary  

1. Sign up for a Cloudinary account at Cloudinary.  
2. Obtain your **Cloud Name**, **API Key**, and **API Secret** from the Cloudinary dashboard.  
3. Add these details to your `.env` file:  

   ```env
   CLOUDINARY_CLOUD_NAME=<your-cloud-name>
   CLOUDINARY_API_KEY=<your-api-key>
   CLOUDINARY_API_SECRET=<your-api-secret>

## Google SMTP Setup  

Google SMTP is used to send emails such as OTPs and course-related notifications.  

### Steps to Set Up Google SMTP  

1. Enable **"Less Secure Apps"** & **2-Step Verification** in your Google account settings.  
2. Create a **Web App** using your Google account, which provides a default app password.  
3. Add the Gmail credentials (email & generated password) to the `.env` file.  

## 3. Key Features  

### User Profile Management  
- Create and update user profiles with profile pictures stored in Cloudinary.  

### Course Management  
- Browse available courses with detailed descriptions.  
- Enroll in courses and access modules, materials, lectures, videos, and assignments.  

### Quizzes and Certificates  
- Complete quizzes to test knowledge.  
- Generate certificates upon course completion.  

### Email Notifications  
- Receive OTPs for account verification and password resets.  
- Get course updates via email using Google SMTP.  

## 4. Step-by-Step Instructions  

### Running the Application  

1. Start the server:  

   ```bash
   node server.js
2. Open your browser and navigate to http://localhost:8080.

## Using the Platform  

### Creating a Profile  

1. Click on **"Sign Up"** or **"Login"**.  
2. If this is your first time to the site:  
   - Click on **Sign Up**, fill out your details, and upload a profile picture.  
3. If you already have credentials:  
   - Click on **Login**.  
4. Enter valid credentials and log in to access the course.

![login](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/login.png)

### Browsing Courses  

1. Navigate to the **"Courses"** section.  
2. Search the course you want to learn.
3. Select a course to view its description and materials.
4. Choose the course that fits your requirement.
![course](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/course.png)

### Enrolling in a Course  

1. Click **"Enroll"** on your desired course.  
2. Access course materials from your dashboard.  
3. After enrolling the course you can start watching the videos related to the course.
4. You can download materials uploaded by the instructor for every module.
5. Here, you can watch videos and attempt assignments and quizzes.  

![Enroll](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/enroll.png)

---

### Completing Quizzes  

1. Select a quiz under your enrolled course.  
2. After selecting the quiz attempt the questions.
3. Submit your answers and view results instantly.  
![Quiz](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/quiz.png)
---

### Receiving Certificates  

1. Complete all available lectures in a course.  
2. Complete all assignments and quizzes available in the course.  
3. Download your certificate from the dashboard.

## 5. Troubleshooting  

| **Issue**                  | **Cause**                          | **Solution**                                    |
|----------------------------|------------------------------------|------------------------------------------------|
| Server not starting        | Missing dependencies               | Run `npm install` to install missing packages.  |
| Database connection error  | Incorrect credentials in `.env` file | Verify database credentials are correct.       |
| Images not uploading       | Incorrect Cloudinary API configuration | Check Cloudinary API key, secret, and cloud name in `.env`. |
| Emails not sent            | Incorrect SMTP configuration       | Verify Gmail credentials in `.env` file.       |

---

## 6. Conclusion  

This documentation provides all necessary steps to set up, use, and troubleshoot the Online Learning Platform effectively.






  
