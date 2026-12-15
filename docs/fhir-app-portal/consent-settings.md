---
description: >-
  Set your health plan, the Payer-to-Payer permission end date and the
  sensitive-records option in the Admin Portal, and add the health plans
  members can pick on the Payer-to-Payer form.
---

# Set up data sharing

Members record Provider Access and Payer-to-Payer choices on the member portal's **Data sharing** page (see [Consent Panel](member-portal/consent-panel.md)). They can save a choice only after an administrator sets your health plan and a Payer-to-Payer permission end date that has not passed.

Before you start:

- The deployment lets members change their choices online, that is, it runs in read-write capture mode. See [What the deployment decides](#what-the-deployment-decides).
- If your plan's `Organization` isn't in Payerbox yet, have its National Association of Insurance Commissioners (NAIC) company code or its Taxpayer Identification Number (TIN) at hand.

## Set your plan and the end date

{% stepper %}
{% step %}
In the Admin Portal, open **Data sharing → Consent**.
{% endstep %}
{% step %}
Under **Your health plan**, type the plan's name.
{% endstep %}
{% step %}
Pick the plan from the list. If the list says *No health plan is named like this.*, [add your plan](#add-your-plan).
{% endstep %}
{% step %}
In **Permission lasts until**, set the end date.
{% endstep %}
{% step %}
Select or clear **Let members exclude sensitive records**.
{% endstep %}
{% step %}
Click **Save**.
{% endstep %}
{% endstepper %}

| Setting | What it controls | Rules |
|---|---|---|
| **Your health plan** | The `Organization` that every member choice names as the plan holding the record (`Consent.organization`). | The `Organization` must declare `http://hl7.org/fhir/us/davinci-hrex/StructureDefinition/hrex-organization` in `meta.profile`, without a version. Otherwise members' saves fail. A plan you add on this tab declares it. To pick another plan, click **Change**. |
| **Permission lasts until** | The end date of every Payer-to-Payer permission a member gives (`Consent.provision.period.end`). Members see it on the form. | The date can't be in the past. A new date applies to permissions given after the save. Permissions already on file keep their date. When the date passes, members can't save choices until you set a new one. |
| **Let members exclude sensitive records** | Whether the Payer-to-Payer form lets members choose non-sensitive information only. | On by default. A member who picks it receives no records from other plans: see [Payer-to-Payer permission](member-portal/consent-panel.md#payer-to-payer-permission). |

### Add your plan

{% hint style="warning" %}
Adding the plan saves it at once and reloads the saved end date and sensitive-records option. Save other changes on the tab first, or you lose them.
{% endhint %}

{% stepper %}
{% step %}
Click **Add your plan** under the picker.
{% endstep %}
{% step %}
Enter the **Plan name**.
{% endstep %}
{% step %}
Enter the **NAIC company code** (five digits) or the **TIN** (nine digits, `XX-XXXXXXX`, with or without the hyphen). One code is enough.
{% endstep %}
{% step %}
Click **Add and use this plan**.
{% endstep %}
{% endstepper %}

Payerbox creates the plan's `Organization`, saves it as your plan and shows *Example Health Plan is now your plan*. Members never see this plan on the Payer-to-Payer form.

If an `Organization` already carries the code, Payerbox creates nothing:

| Message | What to do |
|---|---|
| *NAIC code 12345 belongs to Example Health Plan. Nothing was created: use that plan instead.* | Click **Use Example Health Plan as your plan**, then **Save**. |
| *NAIC code 12345 belongs to Example Health Plan, one of the other health plans members can pick. Nothing was created.* | The record is on the **Payer-to-Payer plans** tab. A plan can't be both your plan and a plan members pick, and the form offers no action. |

A TIN that is already taken gives the same messages with *TIN* in place of *NAIC code*.

### Check the result

After **Save**, the page shows *Settings saved*, and the note *Members cannot record choices yet: …* at the top of the card is gone. Payerbox applies the settings to the next choice a member saves. No restart is needed.

While that note is shown, members can't save choices: see [Read-only and unconfigured deployments](member-portal/consent-panel.md#read-only-and-unconfigured-deployments). The note names what is missing, for example *Members cannot record choices yet: pick your health plan; set the date the Payer-to-Payer permission lasts until.*

If something is missing, **Save** lists it above the button and saves nothing:

| Message | Fix |
|---|---|
| *Pick your health plan.* | Pick the plan under **Your health plan**. |
| *The health plan was not found. Pick it from the list.* | Pick the plan from the list again. |
| *Set the date the Payer-to-Payer permission lasts until.* | Set **Permission lasts until**. |
| *The end date has passed. Set a date in the future.* | Set today's date or a later one. |

## Add a plan members can pick

On the Payer-to-Payer form, members pick a previous or concurrent health plan only from this list. Your own plan is never offered. While the list is empty, members can't name a plan.

{% stepper %}
{% step %}
In the Admin Portal, open **Data sharing → Payer-to-Payer plans**.
{% endstep %}
{% step %}
Under **Add a health plan**, enter the **Plan name**.
{% endstep %}
{% step %}
Enter the **NAIC company code** or the **TIN**. One code is enough.
{% endstep %}
{% step %}
Wait for the hint under each code you entered (see the table below).
{% endstep %}
{% step %}
Click **Add health plan**.
{% endstep %}
{% endstepper %}

| Hint under the code | Meaning |
|---|---|
| *This NAIC code is not registered as a previous payer yet.* (or *This TIN …*) | The code is free. |
| *Already registered as Example Health Plan.* | A plan in this list carries the code. **Add health plan** creates nothing. |
| *Not a valid NAIC code: five digits.* or *Not a valid TIN: nine digits, XX-XXXXXXX.* | Correct the code. |
| *Checking…* | The check isn't done. If you click **Add health plan** before it is, the page says *Still checking the code. Try again in a moment.* |

After **Add health plan**, the page shows *Added Example Health Plan*, and the plan appears in the list with its codes, for example *NAIC 12345 · TIN 12-3456789*.

- A code must be unique only within this list. An `Organization` loaded by a data feed, or your own plan, doesn't block a plan with the same code.
- A plan with only a National Provider Identifier (NPI) shows as *NPI …, no NAIC code or TIN on file*. Members can still pick it.
- The Admin Portal can't edit or remove a plan in the list.

For the `Organization` that Payerbox creates for each plan, see [Alongside the member portal](../data-integration/consent/fhir.md#alongside-the-member-portal).

## What the deployment decides

Two things are set when Payerbox is deployed, not on these tabs. **How this deployment is set up**, at the bottom of the **Consent** tab, shows both.

**Capture mode**

| Mode | Members | Administrators |
|---|---|---|
| **read-write** | Record and change choices on the **Data sharing** page. | The **Consent** and **Payer-to-Payer plans** tabs, and the **Data sharing** card on Member Details. |
| **read-only** | See the choices on file. The page points them to Member Services. | The **Consent** tab with the Payer-to-Payer settings turned off, and the **Data sharing** card. No **Payer-to-Payer plans** tab. |
| **off** | No **Data sharing** page. | No **Consent** or **Payer-to-Payer plans** tab, and no **Data sharing** card. |

An operator sets the mode with the member consent access policies when Payerbox is deployed. Payerbox picks up a change within a minute.

**Authorized representatives**: *can act for a member* or *not offered*. The portal offers them only when it runs with `MEMBER_CONSENT_REPRESENTATIVES_ENABLED=true`. A representative's choice that shares more waits for your review in [Consent Reviews](consent-reviews.md). Turn representatives on only if your staff check the documents of authority that representatives upload.

{% hint style="warning" %}
Before representatives are turned off, approve or reject the pending choices in [Consent Reviews](consent-reviews.md). While representatives are off, pending choices can't be reviewed and never take effect.
{% endhint %}

## Audit

Each change writes an audit event with the administrator who made it. The events appear in the Admin Portal's **Audit logs**.

| Action | Audit event |
|---|---|
| **Save** on the **Consent** tab | **Settings Updated** |
| **Add and use this plan** | **Settings Updated** |
| **Add health plan** on the **Payer-to-Payer plans** tab | **Previous Payer Registered** |

## Related

{% content-ref url="consent-reviews.md" %}
[consent-reviews.md](consent-reviews.md)
{% endcontent-ref %}

{% content-ref url="member-portal/consent-panel.md" %}
[consent-panel.md](member-portal/consent-panel.md)
{% endcontent-ref %}

{% content-ref url="../api-reference/resources/consent.md" %}
[consent.md](../api-reference/resources/consent.md)
{% endcontent-ref %}
