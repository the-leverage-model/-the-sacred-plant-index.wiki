**Ontraport** is a multi-purpose CRM and email marketing platform that provides lead management, membership management, ecommerce, marketing and transactional email, affiliate tracking, and a rich automation system for developing the customer lifecycle.

## Overview

Ontraport serves as the backbone of TSP's online business, tying their various websites together into one coherent ecosystem. Within Ontraport, TSP has a database of over 650,000 contacts, along with more than 190 campaigns and 230 sequences that provide automated functionality to move contacts between lists based on active status, send autoresponder emails for various promotions and lead warming, process purchases and deliver digital goods, and other custom features that support TSP's ongoing business.

Ontraport also provides affiliate tracking for TSP's numerous partners.

## Active Contact Management

TSP has built a system of contact groups, campaigns, and sequences to manage contacts and move them from one email sequence to another based on their latest activity. Contacts are generally managed in three groups: Active (less than 45 days since last activity; listed in Ontraport as **All Most Active Subscribers (News and RR)**), **45 Days Inactive** (more than 45 days but less than 89 days since last activity), and **89 Days Inactive** (more than 89 days since last activity). These three groups 

Activity is defined by Ontraport as any action by a contact that modifies their record, such as opening an email, clicking a link in an email, visiting a page that is tracked by Ontraport, purchasing a product, and more. Essentially, any action of significance to TSP will be recorded by Ontraport and noted in their date of last activity.

When an activity is noted by Ontraport, it triggers a path in the campaign [Contacts Now Active Clean Up](https://app.ontraport.com/#!/campaign_builder/edit&id=21). This path:

* Checks to see whether a contact was added in the last 30 days (if yes, waits 21 days)
* Removes the contact from **The Sacred Plant News - Less Active (inactive > 45 days)**
* Removes the contact from **The Sacred Plant Recommends - Less Active (inactive > 45 days)**
* Removes the contact from **The Sacred Plant News - No Activity (>89 Days)**
* Removes the contact from **The Sacred Plant Recommends - No Activity (>89 Days)**
* Checks whether the contact has purchased anything
** If yes, the contact is given the tag **TSP - Active Buyer**
** If no, the contact is given the tag **TSP - Active Subscriber**
* Moves to the Active Evergreen path
* Checks whether the contact has the tag **Active Evergreen** (i.e. are they currently in the multi-phase Evergreen promotion)
** If yes, waits 7 days and checks again (loops until the condition is **no**)
** If no, adds the contact to the sequence **Move reActivated Subscribers back into News and Recommends**

That sequence adds contacts to **The Sacred Plant News** and **The Sacred Plant Recommends** sequences, which are used to deliver occasional marketing emails to contacts. There are versions of these sequences (as shown in the steps above) for 45 day and 89 day inactive contacts, too. There are a number of other campaigns and sequences that automatically manage contacts in other scenarios, but this campaign is the core of TSP's contact management.

## Evergreen

Evergreen marketing is currently TSP's main lead and sales focus. Their evergreen setup spans dozens of web pages across numerous promotions, or **phases** as we'll refer to them here. Those phases are supported and connected by Deadline Funnel campaigns, and Ontraport campaigns and sequences.

### Docuseries Season 1 (DS1)

The sequence that starts everything is **[Healing Secrets Exposed Welcome and Schedule - Evergreen](https://app.ontraport.com/#!/sequence/edit&id=126&object_type_id=0)**. This sequence runs a few different maintenance actions, sends welcome and schedule emails, and adds contacts to the sequence **[Healing Secrets Exposed - Evergreen](https://app.ontraport.com/#!/sequence/edit&id=124&object_type_id=0)** for the first phase. The schedule email that gets sent out contains airing dates specific to that contact, that are added to their record by Deadline Funnel (processed by initial actions in the second sequence).

### Webinar

At the end of the first phase, contacts are added to the sequence **[Evergreen Transition From Docuseries to Webinar Series](https://app.ontraport.com/#!/sequence/edit&id=140&object_type_id=0)**. This sequences processes a couple of actions depending on contacts' activity, the first being to remove them from the sequence if they have purchased any Webinar product, and the second being to move them to the Pain Masterclass (PMC) evergreen phase if they are leads from a particular affiliate promotion.

That alternate path takes them to the Cancer Masterclass (CMC) after PMC is finished, as opposed to the normal order of CMC -> PMC.

The Webinar doesn't appear to actually be part of evergreen, but rather just transitions leads from DS1 to CMC.

### Cancer Masterclass (CMC)

The CMC phase is powered by the campaign **[CMC - EG Main Emails & Initial Member Delivery](https://app.ontraport.com/#!/campaign_builder/edit&id=178)**. This campaign handles both the promotional AR path and the purchase automations.

At the end of this campaign, if leads were previously in the PMC phase, they are diverted to the 7M phase; otherwise, they will move on to the PMC phase next.

This phase of evergreen uses Deadline Funnel to control access to the various pages associated with this promotion.

### Pain Masterclass (PMC)

This phase of evergreen starts with the campaign **[PMC Evergreen Funnel - August 2019](https://app.ontraport.com/#!/campaign_builder/edit&id=185)**. It contains the promotional AR path, while purchase automations are handled by the campaign **[PMC Evergreen Funnel - August 2019 - Book Bundle, Masterclass and Q&A Onboarding - EG](https://app.ontraport.com/#!/campaign_builder/edit&id=186)**.

At the end of this campaign, leads are directed to either the 7M phase, or the CMC phase, depending on whether they previously went through CMC or not.

### 7M

[This phase of evergreen](https://app.ontraport.com/#!/campaign_builder/edit&id=187) promotes a physical product, Organixx 7M+. There is no purchase automation, as this phase only contains four emails, and doesn't actually promote anything until the last email, after which leads are moved into the DS2 Mini Evergreen phase.

### DS2 Mini Evergreen (DS2 mEG)

This phase of evergreen is handled by the campaign **[DS2 Mini Evergreen (incl Buyers)](https://app.ontraport.com/#!/campaign_builder/edit&id=194)**.

The promotion path spans a period of 8 days, with at least 2 emails sent per day.

At any point, if a lead purchases a DS2 mEG product, they are run through the appropriate purchase path, after which they wait 3 days before being added to the next evergreen phase, Pain Articles Mini-Series.

### Pain Articles Mini-Series (Pain MS)

This phase of evergreen is handled by the campaign **[Evergreen Mini-Series - Pain Articles](https://app.ontraport.com/#!/campaign_builder/edit&id=196)**. It is a simple 5-day AR sequence that links DS2 mEG to Cancer Book Evergreen (CB EG). There is no purchase automation in this phase.

### Cancer Book

This phase of evergreen is handled by the campaign **[Cancer Book Evergreen](https://app.ontraport.com/#!/campaign_builder/edit&id=200)**. This campaign is significantly larger more complex than most others in the evergreen chain, due to the number of purchase options, the addition of refund and Buddy Pass paths, and a long promotion period.

At the end of this phase, leads are moved into the Brain Masterclass (BMC) phase.

### Brain Masterclass (BMC)

This phase of evergreen is handled by the campaign **[BMC - Evergreen](https://app.ontraport.com/#!/campaign_builder/edit&id=206)**. It is similar in structure to CB EG, though it does not have a Buddy Pass option so that path does not exist.

This phase is different than the rest, in that it has a 5-day mini-series, EG 101, added to the end within the same campaign, rather than it being split out into a separate phase. Any leads who buy a BMC product are moved to the end of the BMC promotion chain where EG 101 starts, rather than being moved to the end where they would normally be sent to the next evergreen phase.

At the end of the BMC phase, evergreen ends, and leads are added to the sequence **[Moving from Evergreen into News & Recommends](https://app.ontraport.com/#!/sequence/edit&id=141&object_type_id=0) for further processing.

## Notes

When adding a new phase to evergreen, there are two steps at the end of the latest campaign that need to be removed from that campaign and added to the new one: a "Remove Tag" step to remove the tag **Active Evergreen**, and an "Add to Sequence" step to add leads to the sequence **Moving from Evergreen into News & Recommends**.

Also, the newest campaign needs a "Remove from Campaign" step at the beginning to ensure that leads are properly removed from the preceding campaign.

An "Add Tag" step needs to be added at the beginning of the newest campaign as well, with a new tag created which indicates that phase's name + "Evergreen", for quickly identifying what promotions a lead has been sent, and for creating a new group that contains all leads which have been through that promotion.