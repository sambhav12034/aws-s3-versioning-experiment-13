# JOVAC AWS Project - Experiment 13: Enable Versioning in S3

## Group 13
- **Team Leader:** Aditya Singh
- **Team Members:** Akshat Karidhal, Aditya Singh, Hariom Gola, Sambhav Jain

## Objective
To create an Amazon S3 bucket, upload an object, enable S3 Versioning, and verify that multiple versions of the same object are retained.

## Requirements
- AWS account with access to Amazon S3
- Web browser and internet connection
- Sample file (`test.txt`)

## Procedure Summary
1. **Create S3 Bucket:** Logged into AWS Management Console, opened Amazon S3, and created a new bucket with default settings.
2. **Upload Object:** Uploaded `test.txt` (`This is Version 1`) into the newly created bucket.
3. **Enable Versioning:** Navigated to the bucket's **Properties** tab, edited **Bucket Versioning**, selected **Enable**, and saved changes.
4. **Create & Verify Versions:** Modified `test.txt` (`This is Version 2`), re-uploaded it to the same bucket, and enabled the **Show versions** toggle under the **Objects** tab to confirm both versions are retained with unique Version IDs.

## Result
S3 Versioning was successfully configured and tested. Multiple versions of `test.txt` were retained in the S3 bucket with unique Version IDs, protecting data from accidental overwrites.
