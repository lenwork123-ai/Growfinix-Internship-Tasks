# Task 5: Cloud Storage Lifecycle & Media Archiving

## What I built
An Amazon S3 bucket in the Asia Pacific (Mumbai, ap-south-1) region to receive large digital assets, such as cinematic animation videos. A lifecycle rule automatically moves objects to the Glacier Flexible Retrieval storage class after 30 days, to reduce storage costs.

## Steps
1. Opened S3 and created a bucket in ap-south-1 with "Block all public access" turned on.
2. Uploaded a test file to the bucket.
3. Opened the Management tab and created lifecycle rule "move-to-glacier".
4. Set the rule scope to all objects in the bucket.
5. Added a transition to Glacier Flexible Retrieval after 30 days.

## Result
Objects in the bucket move to Glacier Flexible Retrieval automatically 30 days after they are created. The bucket stays private.

## Screenshots
- task5-bucket.png: S3 bucket list showing the bucket in Mumbai
- task5-lifecycle.png: Management tab with the move-to-glacier rule

## Tools
AWS S3, S3 Glacier Flexible Retrieval
