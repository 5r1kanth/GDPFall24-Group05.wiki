# Online Learning Project - Developer Documentation

## Project Overview
The "Online Learning Platform" is a web-based system designed to support digital education. It enables users to explore, enroll in, and access courses, with course materials stored in the cloud. The backend manages user authentication, course administration, and email notifications, while the frontend delivers an engaging user experience.

## Tools and Services Used

### Backend
- **Node.js with Express.js**: Handles server-side logic, routing, and API endpoints.
- **MySQL**: Relational database for storing user data, course information, quiz, certificate and enrollment details.
- **Google SMTP**: Email service for sending notifications (e.g., registration confirmation, course updates).
- **Cloudinary**: Cloud storage for course-related files (e.g., PDFs, videos, images).

### Frontend
- **Web Application**: Built using HTML, CSS, and JavaScript for a responsive and dynamic user interface.

### Testing
- **Jest**: JavaScript testing framework for unit testing and integration tests.
- **Postman**: Postman is used for API testing.

### Development Tools
- **GitHub**: Version control and collaboration.
- **Postman**: API testing and debugging.
- **Visual Studio Code**: Recommended IDE for development.

## Credential Setup

### Cloudinary
1. **Sign Up**: Create an account at [Cloudinary](https://cloudinary.com).
2. **Get API Credentials**:
   - Navigate to the Dashboard.
   - Note Cloud Name, API Key, and API Secret.
3. **Install Cloudinary SDK**:
   - Run `npm install cloudinary` in backend project directory.

### Google SMTP
1. **Set Up Google Account**:
   - Go to Google Account settings [Google Account](https://myaccount.google.com).
   - Under "Security," check if 2-Step Verification is enabled.
2. **Generate App Password**:
   - If 2-Step Verification is on, go to "App Passwords," select "Other" as the app, and generate a password.
   - Save this 16-character password securely.
3. **Enable Less Secure Apps (if no 2FA)**:
   - If 2-Step Verification is off, enable "Less secure app access" under "Security."

### MySQL
1. **Local Setup**:
   - Install MySQL locally from [MySQL Downloads](https://www.mysql.com/downloads).
   - Set up a database named `online_learning_db`.
   - Save database credentials (host, user, password, database name).

### GitHub
1. **Create Repository**:
   - Set up a new repository named `GDPFall24-Group05` on GitHub.
2. **Clone Repository**:
   - Run `git clone https://github.com/5r1kanth/GDPFall24-Group05` to clone it locally.

## Project Setup

### Backend Setup (Node.js with Express.js)
1. **Install Node.js**:
   - Download and install Node.js from [Node.js](https://nodejs.org).
2. **Set Up Project**:
   - Create a directory: `mkdir online-learning-backend && cd online-learning-backend`.
   - Initialize Node.js project: `npm init -y`.
   - Install dependencies:
     ```bash
     npm install express mysql nodemailer cloudinary dotenv jest
     ```

3. **Environment Variables**:
   - Create a `.env` file in the root directory:
     ```env
     PORT=3000
     DB_HOST=localhost
     DB_USER=root
     DB_PASSWORD=db_password
     DB_NAME=online_learning_db
     GOOGLE_SMTP_USER=email@gmail.com
     GOOGLE_SMTP_PASS=app_password
     CLOUDINARY_CLOUD_NAME=cloud_name
     CLOUDINARY_API_KEY=api_key
     CLOUDINARY_API_SECRET=api_secret
     ```

### Database Setup (MySQL)
1. **Create Database**:
   - Run in MySQL client:
     ```sql
     CREATE DATABASE online_learning_db;
     USE online_learning_db;
     ```

2. **Sample Tables**:
   - **Users**:
     ```sql
     CREATE TABLE IF NOT EXISTS Users (
         UserID INT AUTO_INCREMENT PRIMARY KEY,
         Username VARCHAR(50) UNIQUE NOT NULL,
         Password VARCHAR(255),
         Email VARCHAR(255) UNIQUE NOT NULL,
         Role ENUM('Instructor', 'Student') NOT NULL,
         Name VARCHAR(100) NOT NULL,
         Bio VARCHAR(255),
         ProfilePicture BLOB
     );
     ```
   - **Courses**:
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
         LastUpdatedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
         Progress DECIMAL(5,2),
         FOREIGN KEY (UserID) REFERENCES Users(UserID)
     );
     ```
   - **Modules**:
     ```sql
     CREATE TABLE IF NOT EXISTS Modules (
         ModuleID INT AUTO_INCREMENT PRIMARY KEY,
         CourseID INT,
         Title VARCHAR(200) NOT NULL,
         Description VARCHAR(255),
         `Order` INT,
         FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
     );
     ```
   - **Lectures**:
     ```sql
     CREATE TABLE IF NOT EXISTS Lectures (
         LectureID INT AUTO_INCREMENT PRIMARY KEY,
         ModuleID INT,
         Title VARCHAR(200) NOT NULL,
         DownloadableMaterialsURL VARCHAR(255),
         `Order` INT,
         FOREIGN KEY (ModuleID) REFERENCES Modules(ModuleID)
     );
     ```
   - **Videos**:
     ```sql
     CREATE TABLE IF NOT EXISTS Videos (
         VideoID INT AUTO_INCREMENT PRIMARY KEY,
         LectureID INT,
         VideoURL VARCHAR(255) NOT NULL,
         Duration INT,
         DRMProtected BOOLEAN,
         FOREIGN KEY (LectureID) REFERENCES Lectures(LectureID)
     );
     ```
   - **Quizzes**:
     ```sql
     CREATE TABLE IF NOT EXISTS Quizzes (
         QuizID INT AUTO_INCREMENT PRIMARY KEY,
         CourseID INT,
         Title VARCHAR(200) NOT NULL,
         Description VARCHAR(255),
         TotalPoints INT,
         FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
     );
     ```
   - **Quiz Questions**:
     ```sql
     CREATE TABLE IF NOT EXISTS QuizQuestions (
         QuestionID INT AUTO_INCREMENT PRIMARY KEY,
         QuizID INT,
         QuestionText VARCHAR(255),
         QuestionType ENUM('Multiple Choice', 'True/False'),
         CorrectAnswer VARCHAR(255),
         FOREIGN KEY (QuizID) REFERENCES Quizzes(QuizID)
     );
     ```
   - **Enrollment**:
     ```sql
     CREATE TABLE IF NOT EXISTS Enrollments (
         EnrollmentID INT AUTO_INCREMENT PRIMARY KEY,
         UserID INT,
         CourseID INT,
         EnrollmentDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
         FOREIGN KEY (UserID) REFERENCES Users(UserID),
         FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
     );
     ```
   - **Certificate**:
     ```sql
     CREATE TABLE IF NOT EXISTS Certificates (
         CertificateID INT AUTO_INCREMENT PRIMARY KEY,
         UserID INT,
         CourseID INT,
         IssueDate DATE,
         CertificateURL VARCHAR(255),
         FOREIGN KEY (UserID) REFERENCES Users(UserID),
         FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
     );
     ```

### Testing Setup (Jest)
1. **Configure Jest**:
   - Add to `package.json`:
     ```json
     "scripts": {
       "test": "jest"
     }
     ```

## Running the Project

### Backend
1. **Install Dependencies**:
   - Commands:
     ```bash
     cd online-learning-backend
     npm install
     ```

2. **Start Server**:
   - Commands:
     ```bash
     npm run start
     ```
   - Server runs on `http://localhost:8080`.

### Testing
1. **Run Tests**:
   - Commands:
     ```bash
     npm run test
     ```

## Development Workflow
1. **Clone Repository**:
   - `git clone https://github.com/5r1kanth/GDPFall24-Group05`
2. **Branching**:
   - Create feature branches: `git checkout -b feature/<feature-name>`.
3. **Commit Changes**:
   - `git add . && git commit -m "message" && git push origin <branch>`.
4. **Pull Requests**:
   - Submit PRs on GitHub for code review.
