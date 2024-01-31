# AWS S3 Setup Instructions
<b>Project:</b> Craftsy
<br>
<b>File Type:</b> Images
<br>
<b>Allowed Extensions:</b> <i>.png, .jpg, .jpeg, .gif, .webp</i>


This page will guide you through the steps in creating S3 environmental variables for your application. The variables are necessary for sending, storing, and retrieving files with _Amazon Web Services' Simple Storage Service_ (AWS S3).

### If you do not have an AWS account, follow [create a standalone AWS account](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-creating.html) first before proceeding.


### If you have an AWS account:

#### PHASE 1: SETTING UP AN S3 BUCKET
1. Sign in to your [AWS](https://signin.aws.amazon.com/signin?redirect_uri=https%3A%2F%2Fconsole.aws.amazon.com%2Fconsole%2Fhome%3FhashArgs%3D%2523%26isauthcode%3Dtrue%26nc2%3Dh_ct%26src%3Dheader-signin%26state%3DhashArgsFromTB_us-east-2_5e13fb22bf179725&client_id=arn%3Aaws%3Asignin%3A%3A%3Aconsole%2Fcanvas&forceMobileApp=0&code_challenge=4ppI_VgQqBDxT28D9caLB9pCnTmxZhGcLAte5Q5eCKo&code_challenge_method=SHA-256) _Root user_ account.

2. In your management console's search bar, search and click on the "S3" service.

3. Once you are redirected to the S3 serivce, click on "Create Bucket".

4. Modify information in the following sections:
- General Configuration:
  - Select an AWS region closest to you.
  - Create an AWS Bucket name. Refer to [bucket naming rules](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html?icmpid=docs_amazons3_console) for help.

- Object Ownership:
  - Configure to have "ACLs enabled"

- Block Public Access settings for this bucket:
  - Uncheck "Block _all_ public access". As a result, this will also uncheck this options sub-options.
  - Check the box that reads "I acknowledge that the current settings might result in this bucket and the objects within becoming public." (located directly below the options within this section).

5. Click "Create Bucket" then see that you have been redirected back to the S3 main page. Your newly created S3 bucket should be listed under "General purpose buckets".

#### PHASE 2: SETTING UP AN IAM ACCOUNT
6. In your management console's search bar, search and click on the "IAM" service.

7. Click on "Users" under the "Access Management" dropdown option (located on the side navigation menu).

8. Click on "Create User".

9. Modify information in the following sections:
- Specify User Details:
  - Create a username.
- Set Permissions:
  - Select "Attach policies directly" in "Permission options" section.
  - Click on the "Create Policy" button:
    - A new tab should have opened where you are brought to a "Specify permissions" page. Click on "JSON", then add the following JSON to the policy editor:
    <br>
    <b>NOTE: Make sure to replace `<NAME OF BUCKET>` with your actual bucket name.</b>
    <br>
    <b>Example:</b> "Resource": "arn:aws:s3:::demo-s3-bucket/*"

    ```
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "Stmt1420751757000",
                "Effect": "Allow",
                "Action": ["s3:*"],
                "Resource": "arn:aws:s3:::<NAME OF BUCKET>/*"
            }
        ]
    }
    ```
    - Click "Next", create a Policy name, then click "Create policy".
    - Go back to your browser tab where you were creating your user. You should still be on the "Set permissions" page.
    - Click on the refresh icon to refresh the list of permission policies and search for the policy you had just created. Select it, then click "Next".
- Review and Create:
  - If you had followed the directions and see that your policy associated with your user, your user setup should be good! Click "Next".

#### PHASE 3: ACCESS KEY AND SECRET KEY CREATION
10. Click on the user that you had created.
11. Click on "Create access key" (located on the right-side within the "Summary" section).
12. Modify information in the following sections:
 - Access key best practices & alternatives:
   - Select "Application running outside AWS".
 - Set description tag:
   - No need to do anything here!
13. Click "Create Access Key".

#### PHASE 4: UPDATING YOUR APPLICATION'S ENVIRONMENTAL VARIABLES
14. You should now see an access key and secret access key created for your user.
15. Navigate back to your project's _.env_ file, and replace the placeholder values of the S3-related keys:
```
S3_BUCKET=<<replace with your bucket name>>
S3_KEY=<<replace with the generated access key>>
S3_SECRET=<<replace with the generated secret access key>>
```

#### Save your _.env_ file and that's it! Continue on with the rest of the project setup.
    
       
