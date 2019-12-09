## Layout/Look and Feel

### Floating Optin Box

On the newest iteration of TSP's landing page design, there is a video element in the showcase position with an optin form to the right. TSP's request was that, when a visitor scrolls down the page and the optin form moves off-screen, an identical form should appear and float down the page on the right side.

Here is the solution we came up with: https://github.com/the-leverage-model/tsp-floating-optin

It relies on the (preferably immediate) parent container of the optin form to be given the ID **optinbox**, and the script takes care of the rest.

This script was originally written for use with Elementor on **two.thesacredplant.com**. Note that when adding this code to Divi on **thesacredplant.com** landers, the columns containing the Facebook testimonial images had to be given a z-index of 9 in order to allow the optin box to float over them - something was setting them to a high z-index, and setting the optin box container's z-index was not working (it's possible that some aspect of the CSS required to make the floating optin work is not compatible with setting the z-index of the optin).

### Anti-Flicker

We recently set up Google Optimize on both TSP.com and two.TSP.com, to run split tests on various pages.

Presumably because of the way Google Optimize is set up, it required some code to be installed that would prevent pages from rendering on-screen until Google Optimize decided which version of a page a user should see. Here is the solution they provided:

```
<!-- Anti-flicker snippet (recommended)  -->
<style>.async-hide { opacity: 0 !important} </style>
<script>(function(a,s,y,n,c,h,i,d,e){s.className+=' '+y;h.start=1*new Date;h.end=i=function(){s.className=s.className.replace(RegExp(' ?'+y),'')};(a[n]=a[n]||[]).hide=h;setTimeout(function(){i();h.end=null},c);h.timeout=c;})(window,document.documentElement,'async-hide','dataLayer',4000,{'GTM-5WJZ45F':true});
</script>
```

Note that this code block contains an active GTM container ID, which can be swapped out for any other as needed.

It also has a time parameter (in milliseconds) that can be adjusted up or down as needed if flickering persists on page load. Check Google Optimize's help pages for more information.