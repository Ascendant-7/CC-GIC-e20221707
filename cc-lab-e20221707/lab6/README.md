# Cloud Lab 6 Submission — S3 Events with AWS Lambda

Copy this template to `cc-lab-YOUR_ID/lab6/README.md` in your own repository. Follow [the instructions](lab6-instruction.md). Put your screenshots in `lab6/images/` and your function code in `lab6/lambda_function.py`.

- **Student name:** Ang Panha
- **Student ID:** e20221707
- **Learner Lab user name:** user5620100=ANG_PANHA
- **Bucket name:** my-bucket-384361149851
- **Date completed:** 13/12/2026

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

Which files did you upload, and which folders did the function create?

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. Describe, step by step, what happens from the moment you click **Upload** until the log line appears in CloudWatch. Name each AWS service involved.
**You click Upload, and S3 stores the file in your bucket. Because the file landed via a PUT upload, S3 sends an event notification to Lambda. Lambda gets invoked, runs your Python code, copies the object into the <extension>/ prefix, deletes the original key, lists objects in the bucket to count files per folder, and prints 'We have ... file(s).' Lambda sends stdout (print output) and execution logs to your function's log group in CloudWatch Logs.**

2. Why was the trigger limited to **PUT** events? What would happen with **All object create events**? **We pick PUT so it only fires on normal uploads and doesn't fire on copy or other create events. If you use All object create events, it triggers on extra stuff like copies, which can cause a loop if your code copies files into the same bucket without a filter.**
3. The function uses `LabRole`. Which two permissions does this role need for the function to work? **First, S3 object read/write/delete access (GetObject, PutObject, DeleteObject) so the code can copy the file to the new folder and remove the old one. Second, bucket list access (ListBucket) so it can scan the bucket and count how many files are in each folder.**
4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for? **AWS runs your code for you on their servers behind the scenes. You only pay when the function actually runs—based on how many times it gets called and how long it runs (plus your S3 and CloudWatch usage), instead of paying for a server sitting idle all day.**

## Problems and how I solved them (optional)

**No folders created after upload:** I forgot to deploy the Lambda code changes. Once I clicked Deploy and re-tested, the files moved into their extension folders and printed the log lines.

## AI note (optional)

**Suggestion:** Check that the Lambda code changes are Deployed and inspect CloudWatch logs to see what actually ran.

**How I checked it:** I confirmed the code wasn't deployed yet, clicked Deploy, uploaded a test file, and checked CloudWatch logs to verify the We have ... file(s). output.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.
