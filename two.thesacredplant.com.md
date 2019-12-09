**two.thesacredplant.com** is TSP's second site, home to Healing Secrets Examined (Docuseries Season 2) and most of the current evergreen phases.

## Overview

This site was originally built to host TSP's Docuseries Season 2, because the performance of the original site was suffering significantly. It now houses many other pages for various promotions and the evergreen phases, totaling just over 1,000.

The site runs on GeneratePress and Elementor, and we are able to share Elementor-built pages between the two sites by exporting/importing them as Elementor templates.

## Performance

Over time, we found that Elementor has a weakness that can slow a website to a crawl. If page versioning is enabled in WordPress, every version of a page is saved within the database for easy retrieval and comparison later. While they could be stored in a manner that significantly reduces database size, it's likely done this way in order to save CPU cycles when the editor is loading.

When a page is built with Elementor, the resulting HTML code is rather heavy and inefficient. This isn't a problem for most pages, where the typical length is maybe 3-5 screens long. But landing and sales pages on TSP sites tend to be very long, probably 10-20 screens long (or more), and often have complex layouts which require more HTML structure to be generated than usual.

Thus, TSP pages built with Elementor are often very much heavier than normal, contributing to database bloat as more revisions of a page are saved. Database bloat results in longer access times, which slows down page loads.

To add to that, Elementor has an issue (like many other plugins) where it builds up data to be sent in POST requests, often in large payloads, which is then sent back and forth from server to client to server via admin-ajax.php POST requests. As new data is generated to be sent, it gets tacked onto the payload that is traveling in loops between server and client (and doesn't get trimmed of older data that has already been processed). This does not seem to affect pages of typical length and complexity, but when editing pages, this causes the site to grind to a halt over time.

The fix for the first issue is to reduce the number of revisions that WordPress can store, to no more than 5-10. This has helped improve site performance signficantly, though page loads are still plagued by some database bloat as well as the fact that most pages are very large and image-heavy.

The fix for the second issue is to load the site in an incognito window, which resets all plugin POST data and allows the site to function normally for a while. After several hours, the window will usually have to be closed and the site reopened in a new incognito window to continue working.

This second issue mainly affects editing, as most visitors will never spend hours on the site to see this happen on the front end, and, at least on this site, pages on the front end don't run much code, if any, that bounces AJAX requests back to the WordPress core.