# 🚀 Amazon Polly Text Narrator

### AI-Based Text-to-Speech Conversion Using AWS Polly

## Short Description

Developed a serverless pipeline that converts input text files into high-quality speech audio using **Amazon Polly**, **AWS Lambda**, and **Amazon S3**. Users upload text, the system synthesizes speech (MP3) with customizable voice, pitch, and speed, and stores/renders output seamlessly.

## 🛠️ AWS Services Used:

Amazon Polly,
AWS Lambda,
Amazon S3,
AWS IAM,
Amazon CloudWatch,

## 🧰 Technical Tools:

Node.js,
AWS SDK (JavaScript),
AWS CLI,
Visual Studio Code,

## 🧠 Skills Demonstrated:

Serverless architecture design,
Text-to-speech automation,
Cloud integration and file-based workflow,
Voice customization and output encoding,

## 📋 Steps Performed

### Create IAM Role With Policies:

Configured `Lambda_PollyExecutionRole` with `AmazonPollyFullAccess`, `AmazonS3FullAccess`, and `AWSLambdaBasicExecutionRole` permissions.
Enabled secure, least-privilege access for speech synthesis and storage operations.

### Set Up Amazon S3 Buckets:

Created S3 bucket `text-narrator-input` for uploads and bucket `text-narrator-output` for MP3 outputs.
Enabled versioning and lifecycle policies for archival and cost management.

### Develop & Deploy Lambda Function:

Wrote `textToSpeechHandler.js` in Node.js to read text files from S3, invoke Amazon Polly with voice/pitch/speed parameters, save MP3 to output bucket, and log via CloudWatch.
Deployed the Lambda and configured the S3 upload event trigger.

### Test Workflow and Validate Output:

Uploaded sample `.txt` files to the input bucket.
Confirmed Lambda invocation, MP3 creation, and playback quality.
Tweaked voice selection (e.g., Joanna, Matthew) and speech settings for clarity.

## ✅ Final Result:

Automated Text-to-Speech Narration Service

## 💼 Business Implication:

This solution enables enterprises to transform static text into speech quickly and cost-effectively. Ideal for e-learning, accessibility, voice-enabled content, and podcast generation, the pipeline reduces manual narration time and frees teams from managing infrastructure by leveraging fully serverless, voice-driven automation.
