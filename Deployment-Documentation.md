# **Online Learning Project Deployment Documentation**  

This document outlines the steps and requirements for deploying the backend of the **Online Learning Project** on **Railway**, a modern cloud hosting platform. This deployment ensures that the platform remains **scalable, secure, and accessible**, allowing users to efficiently browse courses, manage accounts, and access learning resources.  

---

## **Requirements for Deploying the Online Learning Backend**  

To successfully deploy the backend, the following components are necessary:  

- **Hosting Platform**: Railway is chosen for its simplicity, scalability, and seamless GitHub integration.  
- **Node.js Runtime**: The backend is built using **Node.js** and **Express.js**, requiring Node.js and npm in the hosting environment.  
- **Database**: A **MySQL** instance is needed to store user data, course details, and enrollment records.  
- **Cloud Storage**: **Cloudinary** handles course-related file storage (e.g., PDFs, videos) for efficient management and delivery.  
- **Email System**: **Google SMTP** is used to send notifications, such as registration confirmations and course updates.  
- **Secure Configuration**: **Environment variables** protect sensitive credentials, including database details, API keys, and SMTP passwords.  
- **Code Management**: **GitHub** is used for version control, allowing smooth updates and deployments.  

---

## **Deployment Steps on Railway**  

### **Step 1: Create a Railway Account**  
1. **Sign Up**:  
   - Visit [Railway](https://railway.app) and create an account using GitHub for easy integration.  
2. **Log In**:  
   - Access the **Railway dashboard** to start the deployment process.  

### **Step 2: Link the Project Repository**  
1. **Authorize GitHub Access**:  
   - In the Railway dashboard, grant Railway permission to access your GitHub repositories.  
2. **Select the Repository**:  
   - Choose the `[GDPFall24-Group05](https://github.com/5r1kanth/GDPFall24-Group05)` repository that contains the backend code.  

### **Step 3: Set Up a New Service**  
1. **Create a New Service**:  
   - Click **"New Project"** and select **"Deploy from GitHub."**  
2. **Choose the Backend Repository**:  
   - Select your `GDPFall24-Group05` repository from the available options.  

### **Step 4: Configure Environment Variables**  
1. **Access Environment Settings**:  
   - In the Railway dashboard, navigate to the **"Variables"** tab.  
2. **Add Required Variables**:  
   - Enter the following environment variables based on project configurations:  

   ```env
   PORT=3000
   DB_HOST=<mysql_host>
   DB_USER=<mysql_username>
   DB_PASSWORD=<mysql_password>
   DB_NAME=online_learning_db
   GOOGLE_SMTP_USER=<email@gmail.com>
   GOOGLE_SMTP_PASS=<app_password>
   CLOUDINARY_CLOUD_NAME=<cloudinary_cloud_name>
   CLOUDINARY_API_KEY=<cloudinary_api_key>
   CLOUDINARY_API_SECRET=<cloudinary_api_secret>

### **Step 5: Define Build and Run Commands**  
1. **Specify Build Command**:  
   - In the service settings, set the build command to **`npm install`** to install all project dependencies.
2. **Set Start Command**:
   - Define the start command as **`npm run start`** or **`node server.js`**.

### **Step 6: Deploy the Application**
1. **Trigger Deployment**:
   - Save settings and click **"Deploy"**.
2. **Monitor Deployment Progress**:
   - Watch the deployment logs in the Railway dashboard to ensure the build and startup processes complete without errors.

### **Step 7: Verify the Deployment**
1. **Access the Deployed URL**:
   - Once deployment is successful, Railway provides a generated URL. Open it in a browser to confirm the backend is live.
2. **Test API Endpoints**:
   -  Use a tool like Postman to test key endpoints (e.g., `/api/auth/register`, `/api/courses`) and verify functionality, such as user registration and course retrieval.

### **Step 8: Ongoing Monitoring**
1. **Check Logs and Metrics**:
   - Use Railway’s dashboard to view realtime logs, monitor uptime.