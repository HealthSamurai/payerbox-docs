---
description: >-
  Choose your health plan and the Payer-to-Payer end date in the Admin
  Portal, and add the health plans members can pick on the Payer-to-Payer
  form.
---

# Data sharing settings

The **Data sharing** menu in the Admin Portal holds the settings members need before they can record their data sharing choices on the member portal (see [Consent Panel](member-portal/consent-panel.md)). Until you choose your health plan and set the Payer-to-Payer end date, members can see their choices but can't change them.

## Choose your health plan and the end date

{% stepper %}
{% step %}
In the Admin Portal, open **Data sharing → Consent**.
{% endstep %}
{% step %}
Under **Your health plan**, type your plan's name.
{% endstep %}
{% step %}
Pick your plan from the list. If it isn't there, see [If your plan is missing from the list](#if-your-plan-is-missing-from-the-list).
{% endstep %}
{% step %}
In **Permission lasts until**, set the date.
{% endstep %}
{% step %}
Select or clear **Let members exclude sensitive records**.
{% endstep %}
{% step %}
Click **Save**.
{% endstep %}
{% endstepper %}

| Setting | What it does | What to know |
|---|---|---|
| **Your health plan** | Your own health plan: the payer whose members use this member portal. Every choice a member records names it as the plan that holds the record. | If members can't save their choices after you pick a plan that your data team loaded, ask the team to check the plan's record against [Referenced records](../api-reference/resources/consent.md#referenced-records). To pick another plan, click **Change**. |
| **Permission lasts until** | Each Payer-to-Payer permission a member gives ends on this date. | A new date counts only for permissions given after you save it. When the date passes, members can't save choices until you set a new one. |
| **Let members exclude sensitive records** | Lets a member ask other plans for their non-sensitive records only. | On by default. A member who picks this gets no records from other plans. See [Payer-to-Payer permission](member-portal/consent-panel.md#payer-to-payer-permission). |

### If your plan is missing from the list

If your plan's record came into Payerbox with your member data, you only pick it. If the list doesn't find it, for example on a new deployment, create it here. This record is never shown to members. To add the plans members pick from on the Payer-to-Payer form, see [Add the plans members can pick](#add-the-plans-members-can-pick).

{% hint style="warning" %}
Adding your plan saves it right away and undoes any other unsaved changes on the tab. Save them first.
{% endhint %}

{% stepper %}
{% step %}
Click **Add your plan**.
{% endstep %}
{% step %}
Enter the **Plan name**.
{% endstep %}
{% step %}
Enter your plan's National Association of Insurance Commissioners (NAIC) code in **NAIC company code**, or its Taxpayer Identification Number (TIN) in **TIN**. One is enough. The NAIC code has five digits and is listed in the NAIC Consumer Information Source. The TIN is your plan's federal tax ID: nine digits, `XX-XXXXXXX`.
{% endstep %}
{% step %}
Click **Add and use this plan**.
{% endstep %}
{% endstepper %}

The page shows *Example Health Plan is now your plan*.

If another record already has that code, nothing is created. If the form offers **Use Example Health Plan as your plan**, click it, then click **Save**.

### Check that it worked

After **Save**, the page shows *Settings saved*, and the note *Members cannot record choices yet* at the top of the tab disappears. Members can save their choices right away. Nothing needs a restart.

## Add the plans members can pick

On the Payer-to-Payer form, members choose their previous or other current health plan only from this list. Your own plan is never in it. While the list is empty, members can't name a plan, so add every plan your members might name.

{% hint style="warning" %}
You can't edit or remove a plan after you add it. Check the name and the codes before you click **Add health plan**.
{% endhint %}

{% stepper %}
{% step %}
In the Admin Portal, open **Data sharing → Payer-to-Payer plans**.
{% endstep %}
{% step %}
Under **Add a health plan**, enter the **Plan name**.
{% endstep %}
{% step %}
Enter the **NAIC company code** or the **TIN**. One is enough.
{% endstep %}
{% step %}
Wait for the hint under the code.
{% endstep %}
{% step %}
Click **Add health plan**.
{% endstep %}
{% endstepper %}

| Hint under the code | What it means |
|---|---|
| *This NAIC code is not registered as a previous payer yet.* (or *This TIN …*) | The code is free. You can add the plan. |
| *Already registered as Example Health Plan.* | The plan is already in the list. Don't add it again. |
| *Checking…* | Wait for the check to finish. |

The page shows *Added Example Health Plan*, and the plan appears in the list.

## If a tab or field is missing

The team that runs your Payerbox deployment decides whether members can change their choices online and whether authorized representatives can act for members. **How this deployment is set up**, at the bottom of the **Consent** tab, shows what they chose.

| What you see | Why | What to do |
|---|---|---|
| No **Payer-to-Payer plans** tab. **Permission lasts until** and **Let members exclude sensitive records** are greyed out. | Members can only view their choices online, and Member Services records changes (read-only capture mode). | Set only **Your health plan**. If members should change their choices online, ask the team that runs your deployment. |
| No **Consent** tab under **Data sharing**. | Data sharing choices are turned off: members have no **Data sharing** page (capture mode off). | Ask the team that runs your deployment. |
| *Authorized representatives: not offered* in **How this deployment is set up**. | Members can't name a representative to act for them. See [Authorized representatives](member-portal/consent-panel.md#authorized-representatives). | Ask the team that runs your deployment, if your staff will check the documents that representatives upload. |

After the team makes a change, reload the page a minute later to see it.

{% hint style="warning" %}
Before the team turns representatives off, approve or reject the pending choices in [Consent Reviews](consent-reviews.md). While representatives are off, those choices can't be reviewed and never take effect.
{% endhint %}

## Audit

**Audit logs** in the Admin Portal record each change with the administrator who made it:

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
