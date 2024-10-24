## Label Detection Using Google Vision API 

## Steps For Developing a SAAS Application and Deploying it on Google Cloud

## 1. Application Setup

The first step is to set up the basic Node.js application structure. Below is a list of the files we need to create and their purposes:

### List of Files:

- **server.js**: This is the main backend file for our application. It handles requests, processes the uploaded images, and interacts with the Google Cloud Vision API.
  
- **index.html**: This is the frontend file, placed inside a `client/` directory. It contains a form that allows users to upload images to the server for processing.

- **app.yaml**: This file is required for deploying the app on Google App Engine. It specifies the runtime environment and other necessary configurations for the application.

### Directory Structure:

project-directory/  
├── client/  
│   └── index.html  
├── server.js  
├── app.yaml  
└── package.json

Now that the basic structure is in place, we can move on to installing the necessary packages for the project.

## 2. Install Required Packages

Once the Node.js application is set up, we need to install the following packages to handle server functionality and image processing.

### Packages to Install:

- **express**: A web framework for Node.js.
- **multer**: Middleware for handling file uploads.
- **@google-cloud/vision**: The official Google Cloud Vision API client library.

To install these packages, we can use the following command:

"npm install express multer @google-cloud/vision"

This will install all the dependencies required for building and running the application.

## 3. Set Google Application Credentials

To use the Google Cloud Vision API, we need to authenticate with Google Cloud using the **Google Application Credentials**.

### Steps to Set Google Application Credentials:

1. Go to the **Google Cloud Console**.
2. Navigate to **IAM & Admin** > **Service Accounts**.
3. Create a new service account and grant it the **Cloud Vision API User** role.
4. Generate a key for the service account (in JSON format) and download it.
5. Then, we need to set the path of the downloaded json using set the `GOOGLE_APPLICATION_CREDENTIALS`

## 4. Application Deployment Setup
 To configure our application for deployment to **Google App Engine**,
**In the `app.yaml` file** in the root directory of the project, We give the following attributes:

runtime: nodejs20  
service: default

This configuration tells Google App Engine which runtime to use (Node.js 20) and assigns the service as the default one.

## 5. Explanation of the Code

- **server.js**: This is the server-side code built with Node.js and Express. It handles the image upload from the user, processes the image using **multer** for file upload, and sends the uploaded image to Google Cloud Vision API for label detection. After processing, it returns the detected labels along with confidence scores to the user in an HTML response.

- **index.html**: This is the client-side HTML form that allows users to upload an image. It contains a file input that lets users select an image from their system and submit it to the server for processing. The form is simple and designed to interact with the server-side logic in `server.js` for label detection.

## 6. Final Output

Once the application is successfully deployed, users will be able to upload an image, and the app will display the detected labels along with their confidence scores.

## 7. Code Setup Screenshot

![Code Setup Screenshot](https://github.com/user-attachments/assets/36feb7a7-e663-41ea-b8d0-8ffb430a5eee)

## 8. Hosted Website on Google Cloud

Once deployed, the application will be hosted on Google Cloud. Below are screenshots showing the hosted app:

![Hosted Website Screenshot 1](https://github.com/user-attachments/assets/e5c58d9f-eac4-4bb0-99c4-7f1723bf863d)

![Hosted Website Screenshot 2](https://github.com/user-attachments/assets/a0e64dc1-0a13-4a29-836d-69e021a50f83)

## 9. Image Analysis Output

Once an image is uploaded, the detected labels and their confidence scores will be displayed:

![Image Analysis Output](https://github.com/user-attachments/assets/f10f21d6-c073-4ea1-95e1-1b8535b27cbd)

---
## 10. URL Of The Application

[https://saas-application-439600.uc.r.appspot.com/](https://saas-application-439600.uc.r.appspot.com/)

## 11. State of the System

The system is **fully working**. The image upload, label detection, and response processing through the Google Cloud Vision API are all functioning as expected. The application is successfully deployed on Google Cloud Platform, and the live application can be accessed via the provided URL.
