**thesacredplant.com** is TSP's primary site, housing Healing Secrets Exposed (Docuseries Season 1), and Healing Secrets Explained (Webinar).

## Overview

This site was TSP's first website, established at the root domain. It contains over 800 pages, most of which are no longer in use.

It runs on the Divi theme and page builder, though in late 2018 or early 2019, we installed Elementor as well in order to bring in page designs we had created in **[[two.thesacredplant.com]]**.

## Divi and Elementor

Divi is an older page builder with a heavy codebase. Its performance on thesacredplant.com varies, but generally it struggles on the back end, sometimes failing to load a module for editing, and other times failing to load a page in the editor at all.

When we first began working with TSP, we sifted through hundreds of pages to collect and consolidate massive chunks of CSS added to pages within the Divi editor. We ended up with over 90,000 lines of CSS, of which there were only ~1,700 unique selectors + rules.

**NEED TO CONFIRM LOCATION OF CONSOLIDATED CSS**

There are also ~135 lines of CSS in the database, in the WordPress Customizer. **TO BE MOVED TO FILE**

Elementor, while not nearly as heavy or clumsy as Divi, has not been without problems on TSP's sites.

We have noticed that when a site has had more than a couple of hundred pages built with Elementor, with page version history turned on, especially with pages that are very long and resource-heavy (many images, etc.), the site will begin to slow dramatically. This seems to be due either to a database bloating issue, or to a caching bug that causes all versions of a page's history to be loaded into memory on page load.

[[David Favor|Hosting]] has implemented a workaround to resolve the issue, and has raised it to the Elementor dev team to be permanently fixed.

**WARNING: Elementor cannot be used on a page that has been created within Divi, or vice versa, or else the page will very likely corrupt or have its contents entirely overwritten.**