# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** CHANTHA Mengkong
- **Student ID:** e20221526
- **Learner Lab user name:** 632665601446
- **Bucket name:** `my-bucket-632665601446`
- **Date completed:** 10/12/2026

In this lab, I uploaded files to an S3 bucket and used an S3 event notification to invoke a Lambda function. The function moved each uploaded object into a folder named after its file extension and logged the file counts to CloudWatch Logs.

## Files sorted by type

![Uploaded files organized into type folders](images/01-s3-organized.png)

The screenshot shows the `html/` and `js/` folders created in the bucket. The function determines the folder from each object's extension, so the uploaded files shown were HTML and JavaScript files. The screenshot does not show their original filenames.

## CloudWatch logs

![CloudWatch log events from the Lambda function](images/image.png)

The log events include successful counts such as `We have 1 html file(s).` and `We have 1 js file(s).`. The screenshot also shows `NoSuchKey` errors from `CopyObject` when the source object was no longer present.

## Function code

My function code is in [lambda_function.py](lambda_function.py).

## Questions

### 1. What happens after I click Upload?

1. The AWS Console sends the selected files to **Amazon S3**, which stores them as objects in `my-bucket-632665601446`.
2. S3 emits an object-created event for each matching upload and sends the event notification to **AWS Lambda**.
3. Lambda starts the function using its execution role, `LabRole`. The event contains the bucket name and uploaded object key.
4. The function uses **Boto3** to call S3 `CopyObject`, copying the object to a key such as `html/<filename>`, and then `DeleteObject` to remove the original.
5. The function calls `ListObjectsV2` to count the files in the folders and prints the counts.
6. **Amazon CloudWatch Logs** receives the function's standard output and Lambda's invocation logs, where the messages appear in the log stream.

### 2. Why limit the trigger to PUT events?

The function copies each uploaded file to its type folder. Limiting the notification to PUT events prevents the copy operation from invoking the function again. If the trigger used all object-created events, the copy itself could generate another event and cause the function to process its own output repeatedly.

### 3. Which permissions does `LabRole` need?

The role needs permission to perform the S3 operations used by the function: `s3:GetObject`, `s3:PutObject`, and `s3:DeleteObject` on the bucket's objects, plus `s3:ListBucket` on the bucket itself. It also needs CloudWatch Logs permissions to create log groups and streams and write log events (`logs:CreateLogGroup`, `logs:CreateLogStream`, and `logs:PutLogEvents`).

### 4. Who runs the code, and what do you pay for?

AWS Lambda runs the code on AWS-managed infrastructure when S3 invokes the function; I do not manage or start a server. Lambda charges are based primarily on requests and execution duration, with the amount of memory allocated also affecting compute cost. S3 storage and requests, and CloudWatch Logs ingestion and storage, may also incur charges.

## Problems and how I solved them (optional)

The CloudWatch screenshot shows `NoSuchKey` errors from `CopyObject`, indicating that some invocations tried to copy an object whose source key was already missing. S3 event notifications can be delivered more than once, and concurrent or repeated processing can encounter an object that another invocation has already moved and deleted. The screenshot also shows successful HTML and JavaScript file-count messages. The function currently does not handle a missing source object, so this remains a limitation rather than a confirmed fix.

## AI note

I used an AI assistant to help draft the event-flow explanation and describe the permissions used by the function. I checked the explanation against `lambda_function.py` and the uploaded CloudWatch screenshot, including the successful file-count messages and the `NoSuchKey` errors.

## Clean up

I deleted the Lambda function and emptied and deleted the S3 bucket after capturing the screenshots.

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.