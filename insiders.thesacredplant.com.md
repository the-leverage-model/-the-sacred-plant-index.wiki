**insiders.thesacredplant.com** (inTSP) is TSP's second membership site, and contains an archive of all TSP content arranged in a course-based architecture.

## Overview

This site is built on GeneratePress and Elementor, and provides buyers of TSP's various Insider memberships with monthly access to a partial or complete course catalog depending on the membership level.

## Membership Management

Access to this site is managed by AccessAlly, which uses Ontraport as its CRM backend and controls access based on a number of tags to determine whether a contact has a certain level of membership.

Passwords for contacts are stored in Ontraport in the custom field **aaPassword**. This field is synced with WordPress on account creation and whenever a password reset is performed, so that an email can be sent to members with their login credentials.

There are a number of tags in Ontraport associated with inTSP:

### Status Tags

Status tags are those tags used by AccessAlly to determine a user's current membership conditions, such as what they should have access to. Replace "x" in each tag with one of the level indicators, **ia, insp, inf,** or **insider**:

* **xFullMember** - status tag for paying members, used to grant access to pages that are only for paying members.
* **xBuddyPass** - status tag for BOGO members, used to grant access to pages that are only for BOGO members.

Note: these two tags should never be used on the same page. If access to a page should be granted to all members, use the **xHasAccess** tags instead.

* **xAccessRevoked** - status tag for all members, used to tell AccessAlly that a member no longer has access (usually due to nonpayment).
* **xHasBuddy** - status tag that does not affect AccessAlly, but rather is used to indicate in a contact's record that they have an active BOGO member associated with their membership.

### xHasAccess

This status tag, preceded by a membership level identifier, tells AccessAlly to grant access to content associated with those tags. Without these tags (or one of the member type tags), a visitor or user won’t be able to access any page except the front page and the login page. Both full members and BOGO members have these tags according to their membership level.

### Buddy Pass Tags

The Buddy Pass tags must be added manually to a contact in order to grant them Buddy Pass access to a membership level. The four BOGO tags are:

* **Insider's Alpha BOGO**
* **Inspired BOGO**
* **Informed BOGO**
* **Insider BOGO**

### Trigger Tags

Trigger tags are those used in Ontraport to manually trigger certain actions.

* **xManualAccess** - grants manual access to a contact as needed. **Note that this bypasses checkout/payment altogether** - this tag will not trigger any sort of paid subscription, and instead gives permanent access to the tagged contact.
* **iaRegenerate** - tells WordPress to regenerate the user's password, after which Ontraport will send the user an email with updated credentials.
* **iaPasswordRemind** - sends a reminder email to a tagged user with their current login credentials.
* **x Refund** - preceded by **Insider's Alpha, Inspired, Informed,** or **Insider**; should be used only when a refund has been issued. This tag removes all access, and if the member's contact record has a **HasBuddy** tag from any tier, CS will get a reminder email to remove that buddy's access as well.
* **x Cancelled** - preceded by **Insider's Alpha, Inspired, Informed,** or **Insider**; should be used when no refund will be issued. Same process as the refund tags.

### Other Tags

* **xPaymentSuccess** - control tag that, when added manually or by an automation, causes a contact to exit or skip the dunning process.