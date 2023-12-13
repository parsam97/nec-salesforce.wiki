<!-- Add notes from the girls -->

## Introduction
This document explains how to use Salesforce data to trigger email campaigns in MailChimp. It is intended for users who may not be very familiar with technical terms.

## Overview
Salesforce, a customer relationship management tool, is used to store information about individuals, including their email addresses. This information is automatically transferred (synchronized) to MailChimp, a platform for sending email campaigns, every day at 6 p.m.

## Key Terms
- **Salesforce**: Where we store data about individuals.
- **MailChimp**: Where we send emails to these individuals.
- **Synchronization**: The process of updating MailChimp with the latest data from Salesforce.
- **Campaign Tracker**: A special field in Salesforce that helps us decide which email campaign a person should receive in MailChimp.

## Data Synchronization
Each day, at 6 p.m., information from Salesforce is updated in MailChimp. The data sent from Salesforce to Mailchimp are **Contact Records**. Data such as:
- Name, email address, and other contact-related information.
- The stage the applicant is in, and other opportunity information, related to the **Contact record**.
- The 'Campaign Tracker' value (under the **Contact record**), which is crucial for deciding the email campaign they should receive.

## Triggering Campaigns in MailChimp
Once the data is in MailChimp, email campaigns are triggered based on the 'Campaign Tracker' value. This process involves two main steps:
1. **Segmenting in Salesforce**: In Salesforce, admins will initially define how to individuals get segmented (e.g., based on their contact or opportunity details - as you wish) and set the appropriate 'Campaign Tracker' value for each desired segmentation. This is done on the backend in setup by an admin ONCE.


<!-- Provide link and screenshot -->
<!-- You have to refer to Salesforce How to documentation - I will link -->


2. **Creating Campaigns in MailChimp**: Then on Mailchimp, you create an email campaign in MailChimp and set it to target individuals based on their 'Campaign Tracker' value, which comes from Salesforce.
We are currently able to segment based on the following opportunity data:
    * Cancellation Reason
    * Close Date
    * Closed Lost
    * Closed Won
    * First Intrc Author
    * Has Latest Opportunity
    * Is Closed
    * Is Won
    * Next Deadline
    * Next Target
    * Owner Name
    * Parent Stage
    * Plan Label
    * Plan Name
    * PStage Before Close
    * Record Type
    * Specialization Name
    * Stage Before Close
    * Stage Index // provide map of stage to index
    * Stage Name
    * Term Name
    * Term Start Date
... and all contact and account (business, institiution, etc.) information


## Handling Different Trigger Mechanisms
There are two scenarios in which a campaign can be triggered in MailChimp:
- **Immediate Trigger**: A person is imported into MailChimp with a 'Campaign Tracker' value that immediately qualifies them for a specific campaign.
- **Delayed Trigger**: A person is initially imported into MailChimp with some 'Campaign Tracker' value, but this value changes later, qualifying them for a different campaign.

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
