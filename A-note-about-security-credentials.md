# Overview

AWS discourages using your root credentials. Instead, it promotes _limiting_ *who* can access resources and *what* resources can be accessed by issuing granular permissions attached to individual credentials. From [their IAM page](http://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html):

> AWS Identity and Access Management (IAM) is a web service that helps you securely control access to AWS resources for your users. You use IAM to control who can use your AWS resources (authentication) and how they can use resources (authorization).

![IAM page](https://i.imgur.com/26g2n6F.png)

For this demo, we'll be using credentials limited to *only* the services we'll be using. It's not perfect by any means, but it's a good start:

![iam-credentials](https://i.imgur.com/mjvqqTP.png)