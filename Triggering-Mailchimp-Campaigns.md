## Introduction
This document explains how to use Salesforce data to trigger email campaigns in MailChimp. It is intended for users who may not be very familiar with technical terms.

## Overview
Salesforce, a customer relationship management tool, is used to store information about individuals, including their email addresses. This information is automatically transferred (synchronized) to MailChimp, a platform for sending email campaigns, every day at 10 p.m.

## Key Terms
- **Salesforce**: Where we store data about individuals.
- **MailChimp**: Where we send emails to these individuals.
- **Synchronization**: The process of updating MailChimp with the latest data from Salesforce.
- **Campaign Tracker**: A special field in Salesforce that helps us decide which email campaign a person should receive in MailChimp.

## Data Synchronization
Each day, at 10 p.m., information from Salesforce is updated in MailChimp. This includes:
- Name and email address.
- The stage of interaction with the individual (e.g., new contact, existing customer).
- The 'Campaign Tracker' value, which is crucial for deciding the email campaign they should receive.

## Triggering Campaigns in MailChimp
Once the data is in MailChimp, email campaigns are triggered based on the 'Campaign Tracker' value. This process involves two main steps:
1. **Creating Campaigns in MailChimp**: You create an email campaign in MailChimp and set it to target individuals based on their 'Campaign Tracker' value from Salesforce.
2. **Segmenting in Salesforce**: In Salesforce, we define how to segment individuals (e.g., based on their interaction stage) and set the appropriate 'Campaign Tracker' value for each segment.

## Handling Different Trigger Mechanisms
There are two scenarios in which a campaign can be triggered in MailChimp:
- **Immediate Trigger**: A person is imported into MailChimp with a 'Campaign Tracker' value that immediately qualifies them for a specific campaign.
- **Delayed Trigger**: A person is initially imported into MailChimp with one 'Campaign Tracker' value, but this value changes later, qualifying them for a different campaign.

## When to Create Duplicate Campaigns
- If there's a possibility that a person could be imported with a 'Campaign Tracker' value that changes later, you might need to create two versions of the same campaign in MailChimp to handle both scenarios.
- If this situation is unlikely, a single campaign version may suffice.

## Summary
To ensure effective email campaign targeting:
- Ensure Salesforce data, especially the 'Campaign Tracker' field, is accurately set based on individual segmentation.
- Synchronize Salesforce data with MailChimp daily.
- In MailChimp, create campaigns targeting the 'Campaign Tracker' values.
- Be aware of the trigger scenarios and create campaign duplicates in MailChimp if necessary.
- Remember, the effectiveness of your email campaigns in MailChimp largely depends on the accuracy and timeliness of the Salesforce data you use.
