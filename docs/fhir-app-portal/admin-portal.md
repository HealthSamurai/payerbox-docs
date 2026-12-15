---
description: >-
  Administrator guide to reviewing, approving, and managing SMART on FHIR
  applications in the Admin Portal.
---

# Admin Portal

The Admin Portal is a private console where administrators review, approve, and manage SMART on FHIR applications.

## Overview

Administrators can:

* **Review Apps** — Evaluate submitted apps and approve or decline them
* **Manage Active Apps** — Monitor apps, view feedback, check sessions, deactivate if needed
* **Configure MPF Publications** — On deployments with the MPF module, choose which contracts and plans are published to the Medicare Plan Finder (see [MPF Publications](mpf-publications.md))
* **Configure the Consent Panel** — Set the plan organization, the Payer-to-Payer end date and options, and the previous payers members can name (see [Data sharing settings](consent-settings.md))
* **Review representatives' consent choices** — Check the document of authority and approve or reject the choice (see [Consent Reviews](consent-reviews.md))

## Review Submitted Apps

When developers submit apps, they appear in the **Under Review** list.

### Review Checklist

Before approving an app, verify:

* **Scopes** — Are the requested scopes appropriate and safe?
* **Redirect URLs** — Are all OAuth URLs valid?
* **Required Links** — Privacy policy, terms of service, homepage
* **App Details** — Description, icon, contact information

### Approve or Decline

1. Open the app from the review list
2. Check all required information
3. Click **Approve & publish** or **Decline**, then confirm in the dialog

To decline, pick a **Reason for decline** (or **Other** and type one) and add **Notes to developer** if needed. The developer sees both and can fix the issues and resubmit.

If the decision cannot be saved, an error message says so and the dialog stays open, so you can try again.

## Manage Active Apps

Active apps are available to patients in the App Gallery.

### Monitoring

For each active app you can:

* **View Feedback** — See patient comments and issues
* **Check Sessions** — Review session logs and usage
* **Deactivate App** — Permanently remove an active app from the gallery

### Deactivating an App

1. Open the app details
2. Click **Deactivate**
3. Confirm in the dialog

Deactivation sets the app's status to **Rejected**, removes it from the App Gallery, and makes it unavailable to patients. This action cannot be undone; to bring the app back, the developer must register and submit it again.

## App Status

| Status           | Description                                                  |
| ---------------- | ------------------------------------------------------------ |
| **Draft**        | Created by developer, not yet submitted                      |
| **Under Review** | Submitted, waiting for admin decision                        |
| **Active**       | Approved and live in App Gallery                             |
| **Rejected**     | Declined at review, or deactivated after going live          |
