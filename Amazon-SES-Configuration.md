This page describes how to setup and configure Amazon SES (that's _Simple Email Service_) for sending email with Authenticatron.

## Generating an Amazon SES API key
Amazon recommends using AWS IAM Roles with the minimum possible privileges. An AWS IAM Role is a pair of credentials (called the _Secret key_ and the _Access key_) that allow Authenticatron to interact with your AWS account. This section describes how to set up such a role.

1. Head to the AWS Management Console, at https://console.aws.amazon.com. 
1. Click _Services_ and search for _IAM_
1. In _Identity and Access Management_, click _Users_.
1. Click _Add user_.
1. Type a descriptive name (like "Authenticatron-SES-User"), and make sure that only the _Programmatic Access_ option is checked.
1. Click _Next_ and skip adding permissions.
1. Add any tags that you require.
1. Review, then _Create user_.
1. Copy the _Access key ID_ and the _Secret access key_ information somewhere safe.
1. Head back to the IAM Console, click _Users_, select the user Authenticatron's supposed to use and copy the _User ARN_.
1. Next, it's necessary to attach a policy to this user account so that it can send email. To do this, follow these steps (https://docs.aws.amazon.com/ses/latest/DeveloperGuide/sending-authorization-identity-owner-tasks-policy.html) using the ARN from earlier.
1. Next, Authenticatron will need to know about the SES Secret key and Access Key. Choose an environment variable name for them, and add these lines to the config.ini file:

```
email_provider=SES;
aws_secret_key=env:AUTHENTICATRON_AWS_SECRET_KEY;
aws_access_key=env:AUTHENTICATRON_AWS_ACCESS_KEY_ID
```
