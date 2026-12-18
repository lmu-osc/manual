# Registration

Code

We create registration pages or other registration avenues for our events for several reasons. Registration helps us keep track of participant numbers for reporting purposes, ensure that trainings reach the intended and most relevant audiences through screening procedures, and collect important information from participants ahead of the event (e.g. attendance mode, preferences, or accessibility needs).

# Registering Event on Pretix

To manage registrations and collect pre-event information, we mainly use the platform: **Pretix**. This section will guide you through the process of setting up registration pages and forms across this platform.

## Administration

Malika will add new team members to the Pretix OSC organization on the OSC server so you can create registration pages for OSC events.

To login on [the server](http://www.pretix.osc.lmu.de/control/), the default login username will be your LMU campus email.

## Using Pretix

The following section walks you through the setup process for creating a new event in Pretix, including general settings, ticket setup, email settings, testing, and example text for event pages and emails.

A useful starting point is to **clone an existing event** and then update the relevant details.

## Event Setup

### Create a New Event (Step 1)

In Pretix, you clone an event during the new event creation flow rather than from inside the existing event’s settings (see Step 3). If copied from another event, most settings can remain unchanged. On the home screen click on “Create a new event” and fill in the information as stated below:

| Field         | Recommendation                                          |
|---------------|---------------------------------------------------------|
| Organizer     | LMU Open Science Center                                 |
| Event Type    | Singular event or non-event shop                        |
| Use Languages | Usually German and English, unless otherwise specified. |

### General Information (Step 2)

| Setting | Recommendation |
|----|----|
| Event name | As specified by Malika in the Issue |
| Short form | **Change this**, as it appears in the event URL. Enter a short, meaningful URL slug based on your event name (e.g., `summer-school-2026`). Choose carefully—this becomes part of your event link and cannot be changed later. |
| Event start time | As mentioned in the event issue |
| Event currency | Let it be EUR, OSC events are free. Check: I do not want to specify taxes now. |
| Default Language | English (unless stated otherwise/the event is in German) |

### Cloning from Existing Event (Step 3)

| Section | What to include |
|----|----|
| Copy Configuration from | Make sure to clone an event that matches your current event setup (in-person, language etc.) as this ensures that most settings will remain the same. |

Now that the event is created you can specify more settings in the “Settings” drop down on the left.

## General Settings

### Basics

| Field | Recommendation |
|----|----|
| Event name | Already specified. Only fill the German name if the event is held in German. |
| Domain | Same as organizer account |
| Contact address | Use the official OSC email address as the event organizer contact: `osc@lmu.de` |
| Imprint URL | <https://www.osc.lmu.de/footer/imprint.html> (make sure to check if this link is updated and working when cloning from an old event) |

### Localization

Usually remains unchanged if copied from another event.

| Field              | Recommendation  |
|--------------------|-----------------|
| Available Language | English, German |
| Default Language   | English         |
| Event Timezone     | UTC             |
| Region             | Germany         |

### Customer and attendee data

Usually remains unchanged if copied from another event.

| Field | Recommendation |  |
|----|----|----|
| Email | Ask for the order email address twice. |  |
| Phone number | Do not ask. |  |
| Attendee names | Ask and require input. |  |
| Ask for email addresses per ticket | Do not ask. |  |
| Ask for company per ticket | Do not ask. |  |
| Ask for postal addresses per ticket | Do not ask. |  |

### Texts

Usually, we do **not** use presale text, voucher text, or confirmation text.

The **Frontpage Text** must be changed and should include:

| Section | What to include |
|----|----|
| Instructors | Names and affiliations of instructors. |
| Abstract | Short description of the event. |
| Target audience | Who the event is intended for. |
| Prerequisites | Required prior knowledge, accounts, or software. |
| Logistics | Whether the event is online, in person, or hybrid; include room or Zoom details where appropriate. |

> **NOTE:**
>
> *Instructors*:\
> *Dr. Katarina Blask*, Leibniz Institute for Psychology (ZPID)
>
> *Abstract*: Transparency and openness in the research process are becoming increasingly important in all scientific fields - including psychology. Accordingly, researchers should not only make research results freely available, for example in the form of scientific articles (open access), but also provide research data, analysis scripts and study materials. However, the reusability of the data made available requires comprehensive research data management (RDM) on the part of the researchers. In particular, research data should be made available in accordance with the FAIR principles, meaning that research data should be Findable, Accessible, and usable (Interoperable and Reusable). In this workshop, you will learn about FAIR data management in psychology by using the data management assistance system DataWiz, which allows you to plan, create and publish FAIR data objects. Specifically, you will 1) get an introduction to FAIR data documentation, 2) create a data management plan, and 3) learn how to organize your data.
>
> *Target audience*: PhD students and post-docs from psychology.
>
> *Prerequisites*: There is no prior knowledge required on research data management or the implementation of the FAIR principles.\
> To participate in the hands-on sessions, please create an account for DataWiz if you do not already have one.
>
> *Logistics*: This event will be held online.

### Shop Design

[TABLE]

### Timeline

| Setting                           | Recommendation         |
|-----------------------------------|------------------------|
| Start of presale                  | Leave empty.           |
| End of presale                    | Set to the event date. |
| Show items outside presale period | No                     |
| Allow modifications               | No                     |

### Display

Show all information except the following:

| Hide | Recommendation |
|----|----|
| Show number of tickets left | Usually no, unless specifically needed for the event. |
| Show variations of a product expanded by default | No |
| Hide all products that are sold out | No |
| Show number of check-ins to customer | No |

### Cart

| Setting | Recommendation |
|----|----|
| Reservation period | 30 |
| Maximum number of items per order | Usually set to **1**, unless otherwise specified. |
| Directly redirect to check-out after a product has been added to the cart. | Yes |

### Waiting List

| Setting                            | Recommendation                    |
|------------------------------------|-----------------------------------|
| Enable waiting list                | Yes                               |
| Automatic waiting list assignments | No. Malika will do this manually. |

## Payments Settings

Nothing needs to be changed if the event is free.

## Plugins

If copied from another event, usually nothing needs to be changed here.

## Tickets

| Setting | Recommendation |
|----|----|
| Automatic waiting list assignments | No. Malika will do this manually. |
| PDF output | Keep active, even if no PDF ticket is sent in the end, as disabling it can cause problems later. |
| Ticket code generator | Random (default, works with all pretix apps) |
| Length of ticket codes | 32 |

### Features

| Feature    | Status  |
|------------|---------|
| Emails     | Enabled |
| Statistics | Enabled |

### API

Not needed, as all bookings are handled through Pretix.

## E-Mail Settings

### General

| Setting | Recommendation |
|----|----|
| Subject prefix | **Change this** depending on the event, e.g. “OSC workshop”. |
| Attach ticket files | No, because we do not send PDFs as tickets. |
| Sender name, signature, and BCC | Usually leave empty unless specified otherwise. Malika’s email will still be indicated. |
| Sales channels for checkout emails | Online shop |

### Calendar Invites

| Setting | Recommendation |
|----|----|
| Attach calendar files | Only attach calendar files if the spot/payment is confirmed. |
| Event description | **Change the text** according to the event and check whether it includes the correct Zoom link or address. |

The calendar invite text should make clear that participants can only join if their order was confirmed or approved. Given our tickets are free, the calender invitation is automatically sent out, but in some cases we have limited seats in person and unlimited seat online, but only one calendar invitation for all ticket types can be sent so we sometimes need to specify that they can only join in person if that in person seat was approved.

> **NOTE:**
>
> Hello
>
> If your order was approved (automatically, or by the organizer if you are not a member of the LMU), you can join in person in X room in X address.
>
> Best wishes\
> Malika (malika.ihle@lmu.de)

### E-Mail Design

Use the simple design with logo.

### E-Mail Content

Add Zoom links to the free order email where appropriate. The exact emails that need to be changed depend on the type of event. For example, some events may require changes to the order approval process.

There is no need to update paid order details.

For free events, check and update the following emails:

| Email Type                   | Action  |
|------------------------------|---------|
| Placed order                 | No need |
| Paid order                   | No need |
| Free order                   | Update  |
| Resend link                  | Update  |
| Order changed                | Update  |
| Payment reminder             | No need |
| Payment failed               | No need |
| Waiting list notification    | Update  |
| Order canceled               | Update  |
| Order Custom mail            | Update  |
| Invoice                      | No need |
| Reminder to download tickets | No need |
| Order approval process       | Update  |

> **NOTE:**
>
> Hello,
>
> Thanks for reserving a seat in our {event name} on {date-and-time of event}.
>
> If you booked a seat in person, please join at {LOCATION ROOM RAUMFINDERLINK}.
>
> If you booked an online ticket, please join us on Zoom:\
> ZOOMLINK.\
> Meeting ID: FIXME\
> Passcode: FIXME
>
> Please cancel your seat if you are no longer able to attend to allow someone on the waiting list to join.
>
> Best wishes,\
> Malika
>
> PS: You can change your order details at {url}

> **NOTE:**
>
> Hello,
>
> we approved your order for X (event) and will be happy to welcome you at our event.
>
> You can join in person in room FIXME in FIXME Munich or on Zoom:\
> https://lmu-munich.zoom-x.de/j/FIXME
>
> Meeting ID: FIXME\
> Passcode: FIXME
>
> Best wishes,\
> Malika
>
> PS: You can change your order details and view the status of your order at {url}

## Taxes

Nothing needs to be changed if the event is free.

## Invoice Settings

Nothing needs to be changed if the event is free.

## Cancellation Settings

### Unpaid or Free Orders

Free orders can always be cancelled. Since current OSC events are free of charge, the other cancellation settings are usually not relevant.

## Products

This section controls which ticket types are available.

If copied from another event, usually nothing needs to be changed here.

Typical ticket types include:

- Online ticket – Member of an LMU unit sponsoring the OSC
- Online ticket – LMU Member
- Online ticket – Non-LMU Member
- In-person ticket – Member of an LMU unit sponsoring the OSC
- In-person ticket – LMU Member
- In-person ticket – Non-LMU Member

### General Product Settings

| Setting         | Recommendation                                         |
|-----------------|--------------------------------------------------------|
| Active          | Yes                                                    |
| Item name       | Use a concise ticket name, such as the examples above. |
| Product type    | Always use an **Admission** product for all groups.    |
| Personalization | Personalized ticket                                    |

### Price

| Setting | Recommendation |
|---------|----------------|
| Price   | 0 €            |

### Availability

Change only the following settings

| Setting                                 | Recommendation        |
|-----------------------------------------|-----------------------|
| Sell on all sales channels              | Yes                   |
| Allow product to be canceled or changed | Yes                   |
| Show waiting list for this ticket       | Depends on the event. |

### Add-ons

Add-ons are not needed for OSC events.

### Additional Settings

| Setting | Recommendation |
|----|----|
| Show number of tickets left | Depends on the event. Default is not shown, but this may be manually adjusted by Malika. |

> **TIP:**
>
> If many tickets are left, do not show the number. If only a few tickets are left, consider showing the number. The manual approval process for tickets may also affect this decision.

### Quotas

Quotas define how many tickets of each type are available.

| Task | Notes |
|----|----|
| Name | Add ticket types such as in-person and online. |
| Total Capacity | Confirmed by Malika |
| Hide tickets or add information | Use this when some ticket types should not be visible or need extra information, e.g. non-LMU tickets. |

For some events, non-LMU tickets are initially set as “to be approved” with their own unlimited quota. Malika may then approve selected registrations, such as TUM or Munich-based participants, and manually adjust the LMU quota. Two to three days before the event, the LMU and non-LMU quotas may be merged.

### Categories

Only use categories for large events with complex ticket structures.

### Questions

Copy the general questions from the previous event if you cloned an event type.

| Question                        | Type            | Applies to |
|---------------------------------|-----------------|------------|
| Attendee name                   | System question | Everyone   |
| What organization are you from? | List            | Everyone   |
| What faculty are you from?      | List            | Everyone   |
| Please specify                  | Text            | Everyone   |

If you are creating a new kind of event from scratch and need to recreate the questions, the lists are in the callout box below. Also make sure to ask instructor/organizer whether they need additional question to know more about their audience.

> **NOTE:**
>
> | Organizations             |
> |---------------------------|
> | LMU                       |
> | LMU Klinikum              |
> | TUM                       |
> | Helmholtz Zentrum München |
> | Other                     |
>
> | LMU Faculties                                         |
> |-------------------------------------------------------|
> | Central University Administration                     |
> | Catholic Theology                                     |
> | Protestant Theology                                   |
> | Law                                                   |
> | Business Administration                               |
> | Economics                                             |
> | Medicine                                              |
> | Veterinary Medicine                                   |
> | History and Arts                                      |
> | Philosophy, Philosophy of Science & Religious Studies |
> | Psychology & Education                                |
> | Study of Culture                                      |
> | Language & Literatures                                |
> | Social Sciences                                       |
> | Mathematics, Informatics & Statistics                 |
> | Physics                                               |
> | Chemistry and Pharmacy                                |
> | Biology                                               |
> | Geosciences                                           |

> **IMPORTANT:**
>
> If requested by the presenter, add those specific questions here too. Examples are operating system for computing skills workshops, data type used for RDM workshops, etc.

Which questions are mandatory depends on the event. Usually, only the first few questions on affiliation are required for statistical purposes.

### Adding Conditional Subquestions

To add conditional subquestions:

1.  Add a new question.
2.  Go to **Advanced** settings.
3.  Click **Question dependency**.
4.  Choose the answer from a previous question that should trigger the subquestion.

## Orders

Only the following columns are relevant:

### All Orders

Tickets that need to be approved appear here.

### Export

Order data can be downloaded as a sheet if needed, for example to send emails from a personal email account.

> **IMPORTANT:**
>
> Delete downloaded data as soon as it is no longer needed. You are not allowed to keep people’s name and email addresses on your laptop or to use them for ny other purposes than this event. If you anticipate the need to send them follow up emails, this needs to be an optional questions in the form - a box people can tick to state that they wish to receive emails beyond the purpose of this event.

## Check-in

Not needed.

## Send Out Emails

If personalized emails need to be sent, they can be specified in the pretix system.

[Click here for information on how Pretix emails work](https://docs.pretix.eu/en/latest/user/events/email.html#e-mail-content)

However, Malika usually sends them manually from her personal work email so as to establish connection with participants and facilitate their emailing back should they have any question or need to cancel their participation.

## Going Online with the Event

Before publishing, always test the design and send test emails to yourself.

### Enable Test Mode

Go to:

**Dashboard → “Your ticket shop is \[status\]” → “Click here to change” → Enable test mode**

### Test Mode Checklist

Go to **Go to Shop**.

Try out all possible ticket types.

Review all test emails and calendar invites carefully.

Return to the Dashboard.

Go to **Test mode** and click **Disable test mode**.

Delete all fake tickets.

Check in with Malika: she will usually test again, give feedback, or approve the event to go online.

> **IMPORTANT:**
>
> Do NOT test the system without enabling the test mode (which can still be activated if the shop is live). We cannot delete test tickets that were created as real tickets and this affects our statistics.

### Receiving Email Notifications

You can receive notification of **New order placed** and ticket cancellation via emails during testing or during the duration of the events.

**Arrow top left → Account and Organization → Settings → User Settings → Turn notifications on/off**

Receiving those notifications helps monitoring waves of registrations upon advertisement, and planning for further dissemination if needed.

### Setting the Event Online or Offline

New projects can be found in the dashboard/shop status. From there, you can test them or set them online/offline once everything else is complete.

Back to top
