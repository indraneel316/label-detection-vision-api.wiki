## Label Detection Using Google Vision API 

### 1. Steps For Developing a SAAS application and Deploying it on Google Cloud

#### 1.1 Install Required Packages

Ensure that you have all the necessary packages installed for the Node.js server to function properly:

- **express**: A web framework for Node.js.
- **multer**: Middleware for handling file uploads.
- **@google-cloud/vision**: The official Google Cloud Vision API client library.

To install these packages, use the following string:

"npm install express multer @google-cloud/vision"

#### 1.2 Set Google Application Credentials

To authenticate with the Google Cloud Vision API, you need to set up the **Google Application Credentials**.

##### Steps to Set Google Application Credentials:

1. Go to the **Google Cloud Console**.
2. Navigate to **IAM & Admin** > **Service Accounts**.
3. Create a new service account and grant it the **Cloud Vision API User** role.
4. Generate a key for the service account (in JSON format) and download it.
5. To set the `GOOGLE_APPLICATION_CREDENTIALS` environment variable, use this string:

"Set GOOGLE_APPLICATION_CREDENTIALS='C:\path\to\your\service-account-file.json'"

This step ensures your application can communicate securely with the Google Cloud Vision API.

#### 1.3 Application Setup and Code Deployment

The next steps involve setting up your project and deploying it to **Google App Engine**.

Ensure that your `app.yaml` file is correctly configured to define the runtime and service.

Example `app.yaml` file as a string:

"runtime: nodejs20  
service: default  
instance_class: F2  
env_variables:  
  NODE_ENV: 'production'"

### 2. Explanation of the Code

- **server.js**: This is the server-side code built with Node.js and Express. It handles the image upload from the user, processes the image using **multer** for file upload, and sends the uploaded image to Google Cloud Vision API for label detection. After processing, it returns the detected labels along with confidence scores to the user in an HTML response.

- **index.html**: This is the client-side HTML form that allows users to upload an image. It contains a file input that lets users select an image from their system and submit it to the server for processing. The form is simple and designed to interact with the server-side logic in `server.js` for label detection.

### 3. Final Output

Once the application is successfully deployed, users will be able to upload an image, and the app will display the detected labels along with their confidence scores.

#### 3.1 Code Setup Screenshot

[Code Setup Screenshot](https://github.com/user-attachments/assets/36feb7a7-e663-41ea-b8d0-8ffb430a5eee)

#### 3.2 Hosted Website on Google Cloud

Once deployed, the application will be hosted on Google Cloud. Below are screenshots showing the hosted app:

[Hosted Website Screenshot 1](https://github.com/user-attachments/assets/e5c58d9f-eac4-4bb0-99c4-7f1723bf863d)

[Hosted Website Screenshot 2](https://github.com/user-attachments/assets/a0e64dc1-0a13-4a29-836d-69e021a50f83)

#### 3.3 Image Analysis Output

Once an image is uploaded, the detected labels and their confidence scores will be displayed:

[Image Analysis Output](https://github.com/user-attachments/assets/f10f21d6-c073-4ea1-95e1-1b8535b27cbd)

---

### 4. State of the System

The system is **fully working**. The image upload, label detection, and response processing through the Google Cloud Vision API are all functioning as expected. The application is successfully deployed on Google Cloud Platform, and the live application can be accessed via the provided URL.
