# Deployment

This project is set up for automated deployment to a self-hosted server. On every successful merge to master, all relevant files will be automatically copied to the server. This is accomplished using Github secrets and the [scp-action](https://github.com/appleboy/scp-action) Github action.

If the project ever needs to move to a different server, you will need to update the secrets in order to ensure the deployment keeps working:

## Updating Github Secrets for SCP
1. Go to [the Settings tab for the stat_dashboard_frontend project on Github](https://github.com/cityofsomerville/stat_dashboard_frontend/settings). You should only be able to access this area if you are a verified project admin.
2. In the left-hand menu, click "Secrets."
3. The secrets to modify are as follows:
- `SERVER_HOST`: the IP address of the server
- `SERVER_USERNAME`: the username to log into the server via ssh
- `SERVER_PASSWORD`: the password to log into the server with `SERVER_USERNAME`
- `SERVER_PATH`: the path to the directory from which files are served. You will need to ensure that the `SERVER_USERNAME` user has write permissions for this directory.

## Via S3

**Note: these instructions are out of date as the project has been moved to a self-hosted server instead; however, we are leaving them here in case anyone would like to move it back to AWS in the future.**

stat_dashboard_frontend was designed and set up for automatic build and deployment to a dedicated AWS S3 bucket, which is a cheap and low-maintenance way to host this static site. These deployment instructions are current as of April 2020 and assume AWS and Github administrator access. It should only need to be done **once**. Once the Github repository, AWS S3 bucket, and AWS IAM user are synced, Github's deployment actions will fire on every merge to master, pushing the latest version of the code live.

If desired, the project could be moved to an alternative hosting platform; however, much of the automated deployment capability would need to be modified.

### Creating an S3 Bucket

1. In the AWS Management Console, go to the S3 dashboard.
2. Click "Create bucket".
3. Fill out a name and region for this bucket. The specific name format doesn't really matter unless you plan to host it on its own separate domain, but you will need it later so make a note of it. Then click next.
4. On the Properties screen, leave everything unchecked and click next.
5. On the next screen, uncheck "Block all public access". You will need to check an "I understand the risks" checkbox. Don't worry about this -- you want the public to be able to see the objects in this bucket (they won't be able to modify them). Then click next.
6. On the next screen, click "Create bucket" to create the bucket.
7. Now that the bucket has been created, click on its name in the list of buckets to make some final changes to it.
8. Click on the "Properties" tab, then the "Static Website Hosting" box. Select "Use this bucket to host a website" and enter "index.html" into the "Index document" field. Then click save.
9. Back at the top of the page, click the "Permissions" tab, then select "Access Control List."
10. Under the "Public Access" heading, click "Everyone." In the menu that pops out, select "List objects," then save.

### Creating an IAM User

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

### Setting up Github Secrets

1. Go to [the Settings tab for the stat_dashboard_frontend project on Github](https://github.com/cityofsomerville/stat_dashboard_frontend/settings). You should only be able to access this area if you are a verified project admin.
2. In the left-hand menu, click "Secrets."
3. We are going to be adding four new secrets: AWS_ACCESS_KEY_ID, AWS_PROFILE, AWS_SECRET_ACCESS_KEY, and BUCKET_NAME. If entries for these already exist, click the "Remove" button next to each one.
4. Click "Add a New Secret." In the Name field, enter BUCKET_NAME. In the Value field, enter the name of your S3 bucket. Then click "Add Secret."
5. Repeat step 4 for the following key/value pairs: AWS_PROFILE with `deployment`, AWS_ACCESS_KEY_ID with the access key for your new IAM user, AWS_SECRET_ACCESS_KEY with the secret access key for your new IAM user.
6. Now that you've created all your secrets, you're ready to test deployment.