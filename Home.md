# Info Site Design

## Why a separate static site?

* There is no need for users to interact with these static pages, and we can build and deploy a static site much faster than the web application. 
* By keeping documents separate from application code, we can keep our development history clean and understandable.
* Jekyll allows us to write our documents in the lovely, easy-to-read [Markdown](https://en.wikipedia.org/wiki/Markdown) markup language, so there is no need for organizing committee members to learn HTML.
* It is convenient to provide links to our Git history to show any changes we make in policy. Transparency is a good thing.


## Why Jekyll?

This site is built with the [Jekyll](http://jekyllrb.com/) static site generator. By writing official pages in Markdown and tracking them on GitHub, we can enable members of the HfH Organizing Committee to edit and track official documents without extensive knowledge of web design or version control. It also helps to keep site design consistent by letting Jekyll layout our pages instead of doing it by hand.

# Routes

* `/` - The landing page
  * General information and exciting stuff
* `/dates` - Important dates
* `/rules` - Competition rules and regulations
  * Should include a link to the history of the rules document
* `/faq` - Frequently Asked Questions
* `/about` - About Us
  * `#people` - Short descriptions/bios of the organizing committee

# Style

## General Design

The site will use [Bootstrap](http://getbootstrap.com/) for sanity. It will use the [Sandstone Theme](https://bootswatch.com/sandstone/) by Bootswatch.

* Nav bar at the top
* [Sticky footer](http://ryanfait.com/sticky-footer/) at the bottom
* Avoid a sidebar if possible