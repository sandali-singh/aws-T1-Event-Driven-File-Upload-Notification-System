# Aws-T3-File-Upload-Notification-System

## Event-Driven File Upload Notification System

Built an Event-Driven File Upload Notification System using AWS serverless services to understand how event-driven architectures work in real-world applications.

Why Event-Driven?

Instead of resource-heavy server polling, event-driven architectures react instantly only when actions happen—building highly scalable, cost-efficient, and decoupled systems.

<br>


## 📌 Project Overview

User: Initiates the process by uploading a file.

Amazon S3: Detects the file upload and acts as the Event Source.

AWS Lambda: Subscribed to S3 events, it automatically triggers and executes your Python code.

Amazon SNS: Receives the message from Lambda and fans it out to the final endpoint.

Email Notification: The final destination, confirming the entire asynchronous workflow completed successfully.

<img width="800" height="400" alt="watermarked_img_817761180071596838" src="https://github.com/user-attachments/assets/91455269-c8dc-46b5-b4e4-8a0a4a0ee9fc" />

fig 1: Architecture flow diagram

<br>

## 📚 What I Learned

✅ Configuring Amazon S3 Event Notifications

✅ Building event-driven workflows with AWS Lambda

✅ Automatically triggering functions based on S3 events

✅ Sending real-time email notifications using Amazon SNS

✅ Managing IAM permissions securely between AWS services

✅ Monitoring and troubleshooting serverless applications with CloudWatch Logs

<img width="800" height="400" alt="Screenshot 2026-08-02 160552" src="https://github.com/user-attachments/assets/1721f04a-6e69-4572-bca5-18695063e9e8" />

fig 2: Here is the alert i received as soon as the file got uploaded.

<br>

## 💡 Key Takeaway

This project helped me understand one of the core principles of cloud computing—event-driven architecture.

Instead of continuously checking for new uploads, AWS services communicate through events, making the solution more scalable, efficient, and cost-effective.

Projects like this are helping me move beyond cloud theory and gain practical experience by building real AWS solutions.
