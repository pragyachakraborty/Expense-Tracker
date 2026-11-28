# Expense Tracker

A full-stack, enterprise-grade financial analytics application designed to track and aggregate personal expenses. The system implements advanced data aggregation pipelines, automated email communications, microservices for data exports, and a transactional premium checkout gateway.

## Key Features

* **Data Aggregation Engine:** Utilizes advanced MongoDB Atlas query pipelines to generate dynamic monthly and daily expenditure breakdown charts.
* **Transactional Premium Checkout:** Integrated with Cashfree Payment Gateway (PG), leveraging automated webhook listeners to update client tier states safely inside isolated operations.
* **Asynchronous Data Export:** Generates on-demand financial spreadsheets compiled via the AWS SDK, streaming download references directly from secure AWS S3 buckets.
* **Performance Pagination:** Implements light-load database cursors to optimize pagination across heavy historical transaction blocks.

---

## Technical Stack & Architecture

* **Runtime & Framework:** Node.js (MVC Architecture) & Express.js
* **Database Layer:** NoSQL via MongoDB Atlas & Mongoose ODM (Data Modeling)
* **Mailer Subsystem:** Automated SMTP password recovery loops via Brevo SDK (`sib-api-v3-sdk`)
* **Security Layer:** Dual-layer verification utilizing JWT authentication and Bcrypt data hashing

---

## Local Setup & Execution Guide

### Prerequisites
Ensure you have the following installed locally:
* [Node.js v22+](https://nodejs.org/) & npm
* **MongoDB Compass** or a connection to a MongoDB Atlas cluster

---

### Installation Steps

1. **Clone the repository and install dependencies:**
    ```bash
       npm install
2. **Configure Environment Variables:**
   Create a .env file in the root directory and map the variables cleanly:
   ```
     NODE_ENV=development
     PORT=4000
     BASE_URL=http://localhost:4000
  
     # Database Configuration
     MONGODB_URL=your_mongodb_atlas_connection_string
     JWT_SECRET=your_jwt_fallback_secret_string
  
     # Payment Gateway Integration
     CASHFREE_APP_ID=your_cashfree_app_id
     CASHFREE_SECRET_KEY=your_cashfree_secret_key
  
     # Communications (Brevo SMTP)
     BREVO_API_KEY=your_brevo_api_key
  
     # Cloud Export Storage (AWS S3)
     AWS_REGION=ap-south-1
     BUCKET_NAME=your_s3_bucket_name
     IAM_USER_KEY=your_aws_access_key_id
     IAM_USER_SECRET=your_aws_secret_access_key   
4. **Boot the Application Server:**
   ```bash
     npm start
Open your browser and navigate directly to http://localhost:4000.
