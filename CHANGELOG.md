# Changelog

## [v2.3.22](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.22)
### XX/XX/2027

**New:**
* The page Table of Contents highlights the section being read as the page scrolls, or the section a link goes straight to, while it is beside the page

**Improved:**
* The page Table of Contents leaves out card titles, and pages with fewer than three headings to list don't show one
* The page Table of Contents text is slightly smaller on sites with a sidebar
* With a sidebar, text starts at the same place on pages with and without a page Table of Contents
* Links in the page Table of Contents menu on phones are easier to tap, and screen readers announce the Table of Contents by name
* Updated the plugin for Previous/Next links, docsify-pagination, to 2.10.2

**Bugfix:**
* The Sidebar highlights the current page when a link goes straight to one of its sections
* Text beside the page Table of Contents keeps to its maximum width again on wide screens
* The closed 'On this page' menu of the page Table of Contents is skipped when using the keyboard
* The page Table of Contents fits very narrow windows, with or without a sidebar
* The ReadMe gives the right setting to show it on every page (`var ToC = true;`)

## [v2.3.21](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.21)
### 12/22/2026

**New:**
* The Continue reading link can show on a page other than the home page, and remember only some pages (the `page` and `remember` settings)

## [v2.3.20](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.20)
### 12/22/2026

**New:**
* Font Awesome 7.3.1 (was 6.6.0), with its newer icons such as Internet Archive (`:fab fa-internet-archive:`)

## [v2.3.19](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.19)
### 12/22/2026

**Bugfix:**
* With a cover page and no navbar, Get started goes right to the first heading

## [v2.3.18](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.18)
### 12/21/2026

**Improved:**
* Pages embedded in an LMS also keep their light link colours, with the dark colour examples in theme.css and custom.css now set to skip them

## [v2.3.17](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.17)
### 12/20/2026

**New:**
* Sites follow each reader's light or dark setting (Auto) by default, as Docsify-This templates and Docsify Site Starter sites do – comment out the Core Dark line in `docs/index.html` for light only

**Improved:**
* Pages embedded in an LMS (`?embedded=true`) are light, as most LMSs are, even when the site follows each reader's light or dark setting – add `&dark-mode=auto` for an LMS with a dark mode
* The home page has an About This Guide section after the Start Reading link
* The Project Info links go to this kit's repository and ReadMe
* The Use this Template button uses the site's font
* The Use this Template button's look is in docsify-v5-core.css (its `template-button` class), so restyling it doesn't touch the pages

## [v2.3.16](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.16)
### 12/18/2026

**Bugfix:**
* With a cover page, the navbar shows at the top of the home page's content once the cover is scrolled past

## [v2.3.15](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.15)
### 12/18/2026

**New:**
* `card-icons-above` keeps a card's icon on its own line above the title, a little larger, and the ReadMe documents it and `card-titles-plain`

**Improved:**
* A card's icon sits beside the title, centred on its first line, and a long title wraps under its first word, not under the icon
* In a list of one card per row, a label such as Section 1 shows just below an icon title
* Secondary and rounded buttons, the sticky Previous/Next bar on phones and the Edit this Page link now also work with the Docsify core theme

## [v2.3.14](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.14)
### 12/18/2026

**Improved:**
* A card's icon sits on its own line above the title, so a long title never wraps under it, and card titles wrap between words, not mid-word
* Card icons are a little larger than the title, in the theme colour, and line up with its left edge; a title on two lines has tighter line spacing
* A card's icon can go at the start of its title link, and a heading that is only a link no longer leaves an empty link for keyboard and screen reader users

## [v2.3.13](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.13)
### 12/17/2026

**Improved:**
* A card list has the same space below it as between its cards, giving a heading after it room

## [v2.3.12](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.12)
### 12/17/2026

**Improved:**
* Every card that is a link shows a theme-coloured border while hovered or focused, as plain-title cards already did

## [v2.3.11](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.11)
### 12/17/2026

**New:**
* Card titles can show in the heading colour, underlined, with a theme-coloured border, only while the card is hovered or focused (`card-titles-plain`, added to a card list)

## [v2.3.10](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.10)
### 12/16/2026

**Improved:**
* Banners grow with large text, such as the 36px of a presented page, so they no longer become a thin strip

## [v2.3.9](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.9)
### 12/14/2026

**New:**
* The Edit this Page link can go to the repository itself instead (`editThisPageLinkTo = 'repo'`), with a folder emoji – one link on every page to the guide's files

## [v2.3.8](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.8)
### 12/12/2026

**Improved:**
* Embedly's script loads only on pages with a preview card (`embedly-card`), as in Docsify-This
* Mermaid diagrams are on by default, as in Docsify-This – Mermaid still loads only on pages with a diagram

## [v2.3.7](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.7)
### 12/11/2026

**New:**
* The Edit this Page link can open each page's Markdown as plain text instead (`editThisPageLinkTo`), like the This page as Markdown link in Grav Open Publishing Space

## [v2.3.6](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.6)
### 12/09/2026

**New:**
* Card images on the left in rows (`card-images-side` with `card-list-rows`), as in Grav Open Publishing Space

**Improved:**
* An icon inside a heading link keeps the text colour like the other icons

**Bugfix:**
* The Warning callout shows its icon again, which Docsify 5.1.0 left blank

## [v2.3.5](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.5)
### 12/07/2026

**Improved:**
* Buttons have white text in dark mode too, so they meet WCAG AA contrast
* The example guide's Applying a License section explains the footer, in place of steps for another platform
* The footer file has the one-line license the guide describes, and the example name is Your Name throughout

## [v2.3.4](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.4)
### 12/05/2026

**Improved:**
* Banner images don't zoom when clicked

## [v2.3.3](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.3)
### 12/05/2026

**Improved:**
* Preview cards have a title for screen readers
* Links inside callouts are a little darker in light mode, so they meet WCAG AA contrast
* The README names the Docsify Site Starter, and its Canvas quiz examples point to the current course

## [v2.3.2](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.2)
### 12/02/2026

**Bugfix:**
* The Edit this Page link works for Codeberg repositories too

## [v2.3.1](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.1)
### 12/01/2026

**Bugfix:**
* Headings that are links, such as card titles, no longer have an empty link in front of them for keyboard and screen reader users
* The Use this Template on GitHub button has WCAG AA contrast

## [v2.3.0](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.3.0)
### 12/01/2026

**New:**
* `announcement-card` style: add it to an announcement (`class="announcement announcement-card"`) for a calm, evenly spaced card with light-label headings and rounded date pills; plain announcements look as before

## [v2.2.2](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.2.2)
### 11/30/2026

**Improved:**
* README: four screenshots of the kit in light and dark, in a new screenshots folder

## [v2.2.1](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.2.1)
### 11/30/2026

**Improved:**
* Embedly cards follow the site's light or dark setting (Light, Auto or Dark), instead of always showing light

## [v2.2.0](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.2.0)
### 11/29/2026

**New:**
* Example guide: the sample pages are now a guide, Open Education Essentials (as in Grav Open Publishing Space), with a cover and a card for each section on its home page, a folder per section and collapsible section groups in the sidebar
* Card list in rows: `card-list-rows` shows one card per row, for cards without images, such as a guide's sections
* Portrait guide cover: `guide-cover-portrait`, added to `guide-cover`, shows a book cover whole at its own shape
* Keep My Place: a Continue reading bar on the home page (on each course's or guide's home page in sites with several), to the Sidebar page last read
* Sticky Previous/Next: on phones, Previous/Next stay in a bar at the bottom of the screen, as on Open Publishing Space guide pages

**Improved:**
* A long site title wraps onto a second line on phones instead of running off the page
* Search stays within the current course or guide on sites with a folder per course or guide
* A guide cover has a faint edge and soft shadow, as in Open Publishing Space, so a light cover stands out from the page
* A card whose title is a link can be clicked anywhere – on its image, title or text – yet is still one link for keyboard and screen reader users, so its image no longer needs to be a second link
* Each page has its own Browser tab title, such as "Week 1 | CPT-363" or "Module 2 | CPT363-1"
* The ← → keys go to the previous and next page
* Updated ReadMe with how the example guide is put together, how to make it your own and how to add a section, and a link to the multiple guides example
* Badges have WCAG AA contrast: the default background is a little darker
* Start Reading again after the guide's section cards, as in Grav Open Publishing Space
* Previous/Next no longer briefly shows the new page partway down before it scrolls to the top
* The home page has the Use this Template button and Project Info links, and no About This Guide section
* Section card titles stay out of search results
* Section 2's opening paragraph is no longer joined to its last learning objective

**Bugfix:**
* Cards in a list are the same height in each row, even when one has fewer parts (such as no subtitle)

## [v2.1.1](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.1.1)
### 11/17/2026

**New:**
* Guide cover: `guide-cover` shows a small cover image with a guide's details and Start Reading beside it, at the top of a guide home
* Site title: a navbar link with `:class=site-title` shows the site's name at the top of pages that hide the sidebar, and on phones
* Course card list: `card-list-courses` for a Courses page, laid out like `card-list-guides` (three cards in a row), with its own name so courses and guides can be styled apart later

**Improved:**
* A Topics letter bar (`[A](#a)|[B](#b)|…`) is styled wherever it is on the page, not only as the first paragraph
* Letters in a Topics letter bar are at least 18px wide, easier to tap or click

## [v2.1.0](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.1.0)
### 11/02/2026

**New:**
* Guide card lists: `card-list-guides` (a list of guides) and `card-list-sections` (a guide's sections) show three cards in a row, with optional `card-lines-2` or `card-lines-3` to trim card text to two or three lines

**Improved:**
* Updated to Docsify v5.1
* Updated Mermaid to 11.17.2 (same as the Grav Mermaid plugin), turned on with the new mermaidDiagrams setting and loaded only on pages with diagrams
* Updated MathJax from 2 to 3.2.2 in the optional LaTeX Plugin lines, adding chemistry (\ce) and other LaTeX extras
* Draw Mermaid diagrams in Mermaid's dark theme when the page is in dark mode (as the Grav Mermaid plugin does)
* Load Embedly platform.js unconditionally instead of only when a card is detected in the DOM
* Add collapsible mobile ToC toggle and fix mobile width/rule bugs
* Pad and contain responsive table labels so long headers don't collide or overflow on mobile
* Unify docsify-v5-core.css and responsive tables plugin across docsify-this and starter kits
* Sync print.css image grid print rules from Docsify-This
* Add optional Mermaid and LaTeX support, commented out by default
* Add Edit this Page position and text settings and fix link vertical alignment
* Enable crossChapter and use a patched pagination plugin that skips external links
* Show pagination page names when the sidebar is hidden, with smaller titles on phones
* Give long navbars (6 or more links) room for their extra rows on phones
* Support a top Edit this Page link below full-width header images
* A card's link button in its own paragraph now sits at the bottom of the card, lined up across the row
* Cards in a list line up across each row (image, title, text), however long their titles are
* Show the navbar on phones instead of merging it into the sidebar (`mergeNavbar: false`), as in Docsify-This
* An empty navbar no longer leaves space above the page
* The sidebar no longer shows briefly while a page that hides it is loading
* A bold first line in a sidebar (such as a guide or course name) shows slightly larger, as a label for the list
* Updated ReadMe

**Bugfix:**
* Add top margin to tables and Mermaid diagrams so they don't sit flush against headings

## [v2.0.0](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v2.0.0)
### 07/27/2026

**New:**
* Built with the modernized and refactored Docsify v5 platform
* Adoption of Docsify v5's new theme system for enhanced customization and a modern user interface
* Use of Marked.js v17+ (from Docsify v5) for markdown rendering, providing improved compatibility and rendering capabilities
* Added support for responsive tables (with thanks and appreciation to @jhildenbiddle for the original Docsify v4 Themeable plugin)

**Improved:**
* Updated ReadMe
* Overall refined visual layout of various Markdown elements
* Skip-link to content button, accessible via tab key (now via Docsify v5)
* Aria attributes for Sidebar toggle button and current page link (now via Docsify v5)
* Assigning proper roles and aria attributes to various site elements (now via Docsify v5)
* Support for keyboard shortcuts, e.g. \ for hide or show Sidebar (now via Docsify v5)
* Focus on hidden Sidebar items is prevented (now via Docsify v5)
* Top navbar can now accept focus (now via Docsify v5)
* Keyboard scrolling is supported within code blocks (via Docsify v5)
* Improved search results, which exclude Markdown formatting syntax (via Docsify v5)
* Added variable for applying Docsify v5 core theme defaults
* Updated support of Docsify config topMargin to CSS var `scroll-padding-top`
* Optional responsive table layout
* Improve toc and toc-narrow display

**Bugfix:**
* Handle use of Coverpage title link with duplicate id
* Fixed Font Awesome plugin regex to only match :fa- prefixed patterns

**Breaking:**
* With the use of Docsify v5, Legacy Browsers (for example, Internet Explorer 11) are no longer supported 

# Changelog

## [v1.3.7](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.3.7)
### 06/03/2026

**Improved:**
* Enhanced search results display with page grouping, section titles, smart deduplication, and keyboard navigation

## [v1.3.6](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.3.6)
### 12/23/2025

**Improved:**
* Hide empty rows in responsive tables
* Left align rows in responsive tables
* Version-lock Font Awesome CSS assets
* Minor refresh of Sidebar UI

## [v1.3.5](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.3.5)
### 11/26/2025

**New:**
* Added sidebar banner image support via HTML image
* Automatic image path resolution for HTML image assets using data-src attribute relative to site base path with fallback support
* Added (long overdue) basic support for printing

**Improved:**
* Improved support for Docsify configuration settings of 'topMargin'

## [v1.3.4](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.3.4)
### 08/01/2025

**New:**
* Added CSS Markdown classes to support cards (`card` & `card-rounded`) and responsive card lists (`card-list`)
* Added CSS Markdown classes to support header overlays on full-width images (`header-image-full-width-headings-overlay` and `header-tall-image-full-width-headings-overlay`)
* Added support for topic index using standard links in first paragraph

**Improved:**
* Updated ReadMe
* Improve visual design of h1 and h2 below top full width image (use HTML tags to keep default styling)

**Bugfix:**
* Minor CSS fixes

## [v1.3.3](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.3.3)
### 07/02/2025

**Improved:**
* Updated to use latest docsify-footnotes plugin (v2.2.1)

## [v1.3.2](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.3.2)
### 04/09/2025

**Bugfix:**
* Set margin instead of padding for images contained in columns

## [v1.3.1](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.3.1)
### 03/04/2025

**Improved:**
* Various minor enhancements to Search plugin
* Adjusted default behaviour of image grid to add needed whitespace (padding) instead of cropping when source images are of different sizes (thanks to a helpful discussion with @davidmalawey)

**Bugfix:**
* Fixed incorrect theme CSS with regards to image scaling (with thanks and appreciation to @harlows for the PR)

## [v1.3.0](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.3.0)
### 03/04/2025

**New:**
* Support for image grid plugin, including customizations (with thanks and appreciation to @gllmAR)
* Include zoom image plugin (not enabled by default)
* Use of Docsify and Docsify Themeable preview build assets for access to upcoming Docsify accessibility enhancements authored by @jhildenbiddle (with thanks and appreciation to John and tested extensively in Docsify-This)

**Improved:**
* Updated ReadMe
* Updated example custom CSS for Moodle LMS
* Updated to latest stable Docsify 4.x preview build (including Marked 4.2.12)
* Support horizontal scrolling in code blocks
* Adjusted bottom margin for summary elements
* Match Docsify-This CSS with Docsify Starter Kits CSS
* Browser-level image lazy loading via plugin 'docsify-loading' no longer enabled by default to match updated Docsify-This behaviour
* Default search plugin settings adjusted to match Docsify-This

## [v1.2.20](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.20)
### 12/03/2024

**New:**
* Added default setting of false for `mergeNavbar` to move Navbar items to the top of the Sidebar on smaller screens

**Improved:**
* Updated CSS with word-wrap for code blocks
* Use of window.matchMedia.addListener replaced with window.matchMedia.addEventListener
* Cleanup HTML
* Match Docsify-This CSS with Docsify Starter Kits CSS

**Bugfix:**
* Scroll offset fix (with thanks and appreciation to @rizdaprasetya for the initial code)
* Added missing Markdown Prism language file
* Fix formatting conflict with Prism formatted code blocks

## [v1.2.19](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.19)
### 10/09/2024

**Improved:**
* Minor theme update

## [v1.2.18](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.18)
### 09/03/2024

**Improved:**
* Updated ReadMe

## [v1.2.17](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.17)
### 07/23/2024

**Improved:**
* Improve accessibility of Font Awesome icons when used for decorative elements (automatic addition of `aria-hidden` attribute assuming decorative icons)

## [v1.2.16](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.16)
### 06/24/2024🏒

**Improved:**
* Adjusted bottom margin for summary elements
* Improved Search plugin results list presentation, including source page title when appropriate

**Bugfix:**
* Check the global variable 'standalone' when setting externalLinkTarget

## [v1.2.15](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.15)
### 06/03/2024

**Improved:**
* Added CSS Markdown class to support responsive HTML images `responsive`

**Bugfix:**
* Added CSS to automatically wrap links that overflow
* Added CSS to automatically wrap code blocks that overflow
* Added CSS to better vertically align 'Edit this Page' emoji and text

## [v1.2.14](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.14)
### 04/29/2024

**Bugfix:**
* Remove CSS for use with accordion elements with plain details/summary elements

## [v1.2.13](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.13)
### 03/04/2024

**New:**
* Support for the Browser-level image lazy loading (with thanks and appreciation to @sy-records for the source plugin 'docsify-loading')

**Improved:**
* Add ability to define custom colors for badges (with thanks to @cmadland for the example use of colored badges)
* Updated ReadMe
* Updated Editor.css file for improved Markdown previews
* Use docsify-loading plugin rather than added Javascript
* Updated example content to include use of footnote
* Reorganize and update custom assets (as used in Docsify-This)

**Bugfix:**   
* Include missing docsify-footnotes plugin

## [v1.2.12](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.12)
### 02/09/2024

**New:**
* Added CSS Markdown class for right-aligned columns `column-right`
* Added CSS Markdown class for full width background gradient header image (`header-image-fade-full-width`)

**Improved:**   
* ReadMe updated

## [v1.2.11](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.11)
### 01/18/2024

**New:**   
* Added CSS Markdown class `reverse-columns`
* Added CSS Markdown class for taller full width header image `header-tall-image-full-width`
* Added CSS Markdown class for rounded button `button-rounded`
* Added CSS Markdown classes for secondary buttons `button-secondary` and `button-secondary-rounded`

**Improved:**   
* Improved image alignment with two column layouts
* Improved contrast for unselected Tabs
* Improved support of logo image in Docsify Sidebar
* Adjusted display of full width header image

## [v1.2.10](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.10)
### 11/27/2023

**Improved:**   
* Added 'onedrive.live.com' to domains made responsive through the automatic addition of the CSS Markdown class `video-container-16by9`

## [v1.2.9](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.9)
### 11/15/2023

**Improved:**   
* ReadMe updated

## [v1.2.8](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.8)
### 08/31/2023

**Improved:**   
* ReadMe updated

## [v1.2.7](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.7)
### 08/25/2023

**Improved:**   
* Updated example custom CSS for LMSs
* Cleanup default CSS
* Adjusted badge colours for dark theme
* Use light/dark theme display for topic indexes
* Clarify light + dark theme use comments
* ReadMe updated

## [v1.2.6](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.6)
### 08/15/2023

**New:**   
*  Support for nav pill (`navpill`) Markdown CSS class

**Improved:**   
* Added 'youtube-nocookie.com' to domains made responsive through the automatic addition of the CSS Markdown class `video-container-16by9`

**Improved:**   
* ReadMe updated

## [v1.2.5](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.5)
### 06/27/2023

**Improved:**   
* Match Docsify-This Markdown file rendering with Docsify Starter Kits CSS (incl. faded header image ToC adjustments and automatic responsive iFrames for YouTube and Google Docs embeds)

## [v1.2.4](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.4)
### 05/08/2023

**Improved:**   
* Refined responsize header line heights

## [v1.2.3](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.3)
### 04/09/2023

**Improved:**   
* Set font of buttons to sans-serif
* Set font of badges to sans-serif
* Refined responsize header font size and line heights

## [v1.2.2](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.2)
### 03/13/2023

**Improved:**   
* Restore initial header spacing except for alerts and blockquotes
* ReadMe updated
* Renamed 'coverpage.md' file to default '_coverpage.md'

## [v1.2.1](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.1)
### 02/13/2023

**New:**
* Support for images with border and rounded border (`image-border`,`image-border-rounded`)
* Support for 75%, 50% and 25% scaled images with border (`image-75-border`,`image-50-border` and `image-25-border`)

**Improved:**   
* Consolidate and simplify example custom CSS for LMSs
* Additional support and improvements for optional dark mode
* Match Docsify-This CSS with Docsify Starter Kits CSS

## [v1.2.0](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.2.0)
### 01/02/2023

**New:**
* Support for 75%, 50% and 25% scaled images (`image-75`,`image-50` and `image-25`)
* Additional languages for Prismjs (Bash, Go, Java, Kotlin, PHP, Python and Swift in addition to the base set https://docsify.js.org/#/language-highlight?id=language-highlighting)

**Improved:**
* Adjust page margins when content is being embedded
* Adjust margins and padding for alerts and blockquotes
* Increase clickable areas for Topics alphabetical index
* ReadMe updated

## [v1.1.4](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.1.4)
### 01/17/2023

**New:**
* Support for optionaly showing the navbar when embedded/standalone (now fully supported with v1.1.2 release)
* Support for displaying a footer ('_footer.md' file) via 'footer' setting in index.html or using the URL parameter 'footer=true'

**Improved:**
* Adjusted opacity of 'header-image-fade' class for improved accessibility

**Bugfix:**   
* Pass 'navbar' URL parameter for page-to-page navigation links

## [v1.1.3](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.1.3)
### 12/15/2022

**New**
* Support for background gradient header image (`header-image-fade`, with thanks to Jamie Adam for original CSS)
* Support for full-width header image (`header-image-full-width`, optional Table of Contents not available)

**Improved:**
* ReadMe updated

## [v1.1.2](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.1.2)
### 11/23/2022

**Improved:**
* Aligned ToC CSS with Docsify-This.net
* Support for scrolling of Table of Contents
* ReadMe updated
* Removed deprecated emoji plugin (as of Docsify v4.13)
* Support for page-to-page navigation when embedded/standalone
* Update example content
* Removed unneeded local ToC plugin assets
* Changed support for light/dark Themeable theme switching to optional

## [v1.1.1](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.1.1)
### 09/02/2022

**Improved:**  
* Reduced page margins when displayed as embedded or standalone
* Adjusted font size and line height for Topics index items
* Added example CSS colours to be the same as Sakai LMS
* Streamlined settings for custom CSS colours
* Updated default site footer behaviour and appearance
* Simplified 'ToC' setting in index.html
* Reduced left margin of page Table of Contents on smaller screens
* Updated Table of Contents plugin items
* Improved example alt text for images
* Added Editor.css file for better Markdown previews
* Improved display of Table of Contents on smaller screens
* Added new Themeable support for light/dark theme switching (OS-level)
* Adjusted link colours for dark theme

**Bugfix:**   
* Added missing Sidebar name and link colour settings
* Support the removal of the '_sidebar.md' file with standalone setting
* Remove unused CSS resources
* Fixed embedded code blocks overflow issues

## [v1.1.0](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.1.0)
### 05/30/2022

**Improved:**  
* Aligned default link colour to be the same as Canvas LMS
* Added example link colours to be the same as Moodle LMS
* Adjusted left Markdown section padding
* Adjusted margins for site name in Sidebar
* Updated example site content
* Added 'standalone' setting in index.html to permanently alter the display of all pages (i.e. hidden Sidebar and Navbar)

**Bugfix:**   
* Fixed 'hidegitlink' URL parameter detection

## [v1.0.8](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.0.8)
### 03/21/2022

**Improved:**  
* Adjusted link colours for improved contrast

## [v1.0.7](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.0.7)
### 02/15/2022

**New:**  
* Added conditional display of page table of contents (`?toc=true`)

**Improved:**  
* Restored user zoom ability for improved accessibility
* Added titles on sub-topic sidebar links for improved accessibility
* Revised JS function `getURLParameterByName` to accept multiple terms (i.e. to support aliases) and also include functionality of previous returnByURLParameterByName function

## [v1.0.6](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.0.6)
### 11/15/2021

**Improved:**  
* Adjusted header line heights for improved readability
* Added initial support for responsive font sizing (480px only)
* Improved badge alignment
* Improved text label spacing for buttons
* Removed unneeded embedded check for Pagination Plugin
* Adjusted right margin of navbar to improve alignment
* Removed background colour from accordions to better support a dark theme

**Bugfix:**   
* Added an additional new line before Edit this Page on GitHub links to ensure proper formatting break

## [v1.0.5](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.0.5)
### 10/15/2021

**Improved:**  
* Relocated images to be within top-level docs folder

## [v1.0.4](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.0.4)
### 10/05/2021

**Improved:**
* Added 'Use this Template on GitHub' button on Sidebar
* Revised Sidebar project links
* Adjusted tall banner images for use in multi-course setups

## [v1.0.3](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.0.3)
### 08/03/2021

**Improved:**
* Added variable for text of Edit this Page on GitHub links to make modifications easier
* Changed JS function name from `getParameterByName` to `getURLParameterByName` for improved clarity
* Added the new JS function `returnByURLParameterByName` to return one of two values based on URL parameter (e.g. choose external link behaviour based on embedded status)

## [v1.0.2](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.0.2)
### 06/16/2021

**Improved:**
* Adjusted custom list bullet presentation

## [v1.0.1](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.0.1)
### 05/30/2021

**Improved:**
* Changed variable name `yourRepoURL` to `gitLinkRepoURL` for improved clarity

## [v1.0.0](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.0.0)
### 05/18/2021

**Improved:**  
* Increased default maximum width of Coverpage
* ReadMe and screenshot updates
* Changed conditional loading of Pagination script to asynchronous
* Adjusted breakpoint for two column display
* Decreased padding between items in navbar

**Bugfix:**  
* Fixed URL to project ReadMe file

## [v1.0.0-preview.2](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.0.0-preview.2)
### 05/10/2021

**Improved:**  
* Moved example Canvas LMS visual style adjustments from index.html to custom.css file
* Adjusted CSS of Headers for improved line wrapping
* Adjusted root base line height to increase lines in Sidebar
* Renamed 'responsive-wrap' class to 'responsive-container' for improved consistency
* Changed default external target link to '_top'
* Updated example styling for matching Docsify pages within Canvas LMS
* Increased padding below custom navbar to support more menu items
* Adjusted header sizes and margins
* List and button style updates
* Updated GitHub repo URL config and documentation
* Relocated embedly script to index.html file
* Changed Welcome page to a top-level item in Sidebar
* Updated example pages and removed home page from Sidebar
* Added example Coverpage (not enabled in index.html file)
**Bugfix:**  
* Fixed label colour for linked badges
* Consistent hover behaviour for linked badges and buttons

## [v1.0.0-preview.1](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/releases/tag/v1.0.0-preview.1)
### 05/04/2021

**New:**  
* Welcome to the preview release of Docsify Open Publishing Starter Kit!