# Deployment

stat_dashboard_frontend is designed and set up for automatic build and deployment to a dedicated AWS S3 bucket, which is a cheap and low-maintenance way to host this static site. These deployment instructions are current as of April 2020 and assume AWS and Github administrator access. It should only need to be done **once**. Once the Github repository, AWS S3 bucket, and AWS IAM user are synced, Github's deployment actions will fire on every merge to master, pushing the latest version of the code live.

If desired, the project could be moved to an alternative hosting platform; however, much of the automated deployment capability would need to be modified.

## Creating an S3 Bucket



## Creating an IAM User

1. In the AWS management console, go to the Identity and Access Management (IAM) dashboard.
2. Select "Users" from the left-hand menu.
3. Select the "Add User" button at the top of the right-hand panel.
4. On the Details screen, give the user a name and check the "Programmatic Access" checkbox, then click the "Next: Permissions" button to continue to the next page.
5. On the Permissions screen, select "Attach existing policies directly," then click the "Create Policy" button directly below. This will open a new tab to create your new policy, but keep the first IAM tab open as you will need to switch back to it later.
6. On the Create Policy screen, select the JSON tab. In the JSON editor below, paste in the following, making sure to replace {BUCKET_NAME} with the name of the bucket you just created.

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::{BUCKET_NAME}"
            ]
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:PutObjectAcl",
                "s3:GetObject",
                "s3:DeleteObject"
            ],
            "Resource": "arn:aws:s3:::{BUCKET_NAME}/*"
        }
    ]
}
```
7. Click the "Review Policy" button at the bottom of the page.
8. Give the policy a name and description. Remember this name since you will need it in the next step. Then click "Create Policy."
9. Close this tab and switch back to the previous tab where you were in the middle of creating the IAM user. Click the "Refresh" button to the upper right of the list of policies. Begin typing in the name of the policy you just created. Once it shows up, select the checkbox next to the name in the leftmost column. Then click the "Next: Tags" button.
10. If you aren't already using tags, skip this step and click "Next: Review" to advance to the next page.
11. Review the details on the next screen to ensure everything looks good, then click "Create User" to finish creating the IAM user.
12. On the final screen, you will see details for your new user, including its name, access key id, and secret access key. You will need these details for the next step, so either download the CSV or keep the tab open.

## Setting up Github Secrets

1. Go to [the Settings tab for the stat_dashboard_frontend project on Github](https://github.com/cityofsomerville/stat_dashboard_frontend/settings). You should only be able to access this area if you are a verified project admin.
2. In the left-hand menu, click "Secrets."
3. We are going to be adding four new secrets: AWS_ACCESS_KEY_ID, AWS_PROFILE, AWS_SECRET_ACCESS_KEY, and BUCKET_NAME. If entries for these already exist, click the "Remove" button next to each one.
4. Click "Add a New Secret." In the Name field, enter BUCKET_NAME. In the Value field, enter the name of your S3 bucket. Then click "Add Secret."
5. Repeat step 4 for the following key/value pairs: AWS_PROFILE with `deployment`, AWS_ACCESS_KEY_ID with the access key for your new IAM user, AWS_SECRET_ACCESS_KEY with the secret access key for your new IAM user.
6. Now that you've created all your secrets, you're ready to test deployment.