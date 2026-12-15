---
description: >-
  Set your health plan, the Payer-to-Payer permission end date and the
  sensitive-records option in the Admin Portal, and add the health plans
  members can pick on the Payer-to-Payer form.
---

# Set up data sharing

Members can't save Provider Access or Payer-to-Payer choices on the member portal's **Data sharing** page (see [Consent Panel](member-portal/consent-panel.md)) until you set your health plan and a Payer-to-Payer permission end date.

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
| **Your health plan** | The `Organization` named as the plan on every choice members record. | Members' saves fail unless the record declares the HRex Organization profile: see [Referenced records](../api-reference/resources/consent.md#referenced-records). A plan you add on this tab declares it. To pick another plan, click **Change**. |
| **Permission lasts until** | The end date of every Payer-to-Payer permission members give. | A new date applies only to permissions given after the save. When the date passes, members can't save choices until you set a new one. |
| **Let members exclude sensitive records** | Whether members can limit a Payer-to-Payer permission to non-sensitive information. | On by default. A member who picks it receives no records from other plans: see [Payer-to-Payer permission](member-portal/consent-panel.md#payer-to-payer-permission). |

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

Payerbox creates the plan's `Organization`, saves it as your plan and shows *Example Health Plan is now your plan*.

If an `Organization` already carries the code, Payerbox creates nothing:

| Message | What to do |
|---|---|
| *NAIC code 12345 belongs to Example Health Plan. Nothing was created: use that plan instead.* | Click **Use Example Health Plan as your plan**, then **Save**. |
| *NAIC code 12345 belongs to Example Health Plan, one of the other health plans members can pick. Nothing was created.* | The record is on the **Payer-to-Payer plans** tab. A plan can't be both your plan and a plan members pick, and the form offers no action. |

A TIN that is already taken gives the same messages with *TIN* in place of *NAIC code*.

### Check the result

After **Save**, the page shows *Settings saved*, and the note *Members cannot record choices yet: …* at the top of the card is gone. Payerbox applies the settings to the next choice a member saves. No restart is needed.

## Add a plan members can pick

On the Payer-to-Payer form, members pick a previous or concurrent health plan only from this list. Your own plan is never offered. While the list is empty, members can't name a plan.

{% hint style="warning" %}
The Admin Portal can't edit or remove a plan after you add it. Check the name and the codes before you click **Add health plan**.
{% endhint %}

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
| *Checking…* | The check isn't done. If you click **Add health plan** before it is, the page says *Still checking the code. Try again in a moment.* |

After **Add health plan**, the page shows *Added Example Health Plan*, and the plan appears in the list with its codes, for example *NAIC 12345 · TIN 12-3456789*.

## What the deployment decides

Two things are set when Payerbox is deployed, not on these tabs. **How this deployment is set up**, at the bottom of the **Consent** tab, shows both.

**Capture mode**

| Mode | Members | Admin Portal |
|---|---|---|
| **read-write** | Change their choices online. | The **Consent** and **Payer-to-Payer plans** tabs, and the **Data sharing** card on Member Details. |
| **read-only** | See their choices but can't change them online. | The **Consent** tab with the Payer-to-Payer settings turned off, and the **Data sharing** card. No **Payer-to-Payer plans** tab. |
| **off** | No **Data sharing** page. | No **Consent** or **Payer-to-Payer plans** tab, and no **Data sharing** card. |

An operator sets the mode with the member consent access policies when Payerbox is deployed. Payerbox picks up a change within a minute.

**Authorized representatives**: whether a representative can act for a member. See [Authorized representatives](member-portal/consent-panel.md#authorized-representatives).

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
