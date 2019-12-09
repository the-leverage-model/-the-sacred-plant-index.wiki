**members.thesacredplant.com** is TSP's primary membership site, and contains an archive of all TSP content arranged in simplified pages for easy digital distribution via member access.

## Overview

This site runs on the Genesis theme, and uses a combination of Elementor and the classic WordPress editor to build and publish pages. Membership access is controlled by [[Ontraport]] via the PilotPress plugin, allowing seamless integration between purchase and delivery of digital goods.

## PilotPress

PilotPress is the heart of the membership site, providing access to ~170 pages of content to 67 membership levels that are used in various combinations to deliver content sold through TSP promotions.

Membership levels are set up within Ontraport directly, and access to those levels is granted by actions in sequences and campaigns that are triggered when a customer buys certain products and packages.

If a buyer does not yet have an account on the members site, PilotPress triggers account creation and their login credentials are sentt to them by email. If they already have an account, PilotPress skips this step.

On the WordPress side, when PilotPress is activated it provides a panel on each page's editor where membership levels can be selected to allow access to that page. When a member logs in and attempts to access a page, PilotPress checks the membership level requirements of that page, then checks with Ontraport to see if that member has the appropriate access.

If they are not allowed to view the page, the PilotPress panel provides an option to redirect them to another page instead.

PilotPress also provides the ability to selectively display content on a page depending on a member's access level, using shortcode tags to wrap content like so:

```
[show_if has_all="LEVEL_A"]
Some content here
[/show_if]
```

This tag would allow content on a page to be rendered only if a member has the tag **Level_A** added to their contact record in Ontraport.

There are several other shortcodes that can be used, with varying effects: https://ontraport.com/support/reference-material/wordpress-shortcodes/

**Note that PilotPress "show_if" shortcodes cannot be nested.**

## Main Menu

The main menu of the members site is built as a Custom HTML widget in the Primary Sidebar widget position. It uses PilotPress shortcodes to show the appropriate menu links to members based on their current level of access. Note that it is currently very messy, and it is recommended that when you need to add a new section, you simply copy/paste the last one in the list (including the opening/closing shortcode tags), and edit the access level(s) and links as needed, to avoid making a mistake in the tiny editing window that pops up.