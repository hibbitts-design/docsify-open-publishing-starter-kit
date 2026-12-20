# Docsify Open Publishing Starter Kit

[![Docsify](https://img.shields.io/npm/v/docsify?label=docsify)](https://docsify.js.org/)
[![MIT license](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/hibbitts-design/docsify-open-publishing-starter-kit/blob/main/LICENSE)

<a href="https://discord.gg/zT8eS8ZG">
    <img src="https://img.shields.io/badge/chat-on%20discord-7289DA.svg" alt="Docsify Discord Chat" />
</a>

> This is a starter kit to quickly create Markdown-based open guides, as well as article, tutorial and documentation websites, with the site generator [Docsify](https://docsify.js.org)  (v5 Preview). Its example guide, Open Education Essentials, is the same guide as in [Grav Open Publishing Space](https://github.com/hibbitts-design/grav-skeleton-open-publishing-space). Global navigation elements can be hidden for seamlessly embedding pages into other platforms or shared as standalone pages. Includes an optional "Edit this Page" link.

**Rather skip GitHub Pages?** The same kind of site works with [Docsify-This](https://docsify-this.net), straight from your Markdown files in any public repo – start from its [Guide Site template](https://github.com/hibbitts-design/docsify-this-guide-site). Choose this kit when you want your own web address and full control of styling; a site started with Docsify-This moves to it as it is.

**Want your own sections first?** The [Docsify Site Starter](https://docsify-site-starter.hibbittsdesign.org/) lays out a new guide or textbook with your own title, sections and pages, shows it live as you go, and publishes it as this kit to a new GitHub or Codeberg repository right from your browser (or downloads it), with your pages in its `docs/` folder.

Docsify sites draw their pages in the browser, with page addresses after a `#`, so search engines like Google, Bing, or DuckDuckGo index little more than the home page.

📸 Docsify Open Publishing Screenshots
---
<a href="screenshots/screenshot.webp"><picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/screenshot-dark.webp"><img alt="Open Education Essentials guide home with its cover, the guide's details, a Start Reading button and section cards" src="screenshots/screenshot.webp" width="49%"></picture></a> <a href="screenshots/screenshot-2.webp"><picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/screenshot-2-dark.webp"><img alt="Section overview with Learning Objectives, and the guide's sections and search in the sidebar" src="screenshots/screenshot-2.webp" width="49%"></picture></a><br>
<a href="screenshots/screenshot-3.webp"><picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/screenshot-3-dark.webp"><img alt="Reading page with an Open Educational Resource callout, headings and a table of the 5Rs" src="screenshots/screenshot-3.webp" width="49%"></picture></a> <a href="screenshots/screenshot-4.webp"><picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/screenshot-4-dark.webp"><img alt="Reading page with a table of the six Creative Commons licenses and the license icons" src="screenshots/screenshot-4.webp" width="49%"></picture></a>

_Docsify Open Publishing Starter Kit – the guide home and a section overview (top), and two reading pages (bottom). Explore a demo at [hibbitts-design.github.io/demo-docsify-open-publishing-starter-kit/](https://hibbitts-design.github.io/demo-docsify-open-publishing-starter-kit/#/)_

📚 The Example Guide
---
- `docs/home.md` – the guide's home page: its cover, Start Reading button and a card for each section
- `docs/what-is-open-education/`, `docs/tools-for-open-course-design/` and the other section folders – each with its `README.md` (the section's first page) and its other pages
- `docs/_sidebar.md` – the reading order, with collapsible section groups (Previous/Next and the ← → keys follow it)

To make it your own:

1. Edit `docs/home.md` with your guide's cover and its section cards, and change or remove its Use this Template button and Project Info links
2. Replace the section folders with your own, and list their pages in `docs/_sidebar.md` (links start from the `docs` folder)
3. Set your site's name – see **Setting the Name of your Docsify Site** below

To add a section:

1. Add a folder for it in `docs`, with a `README.md` and its other pages
2. List them in `docs/_sidebar.md`, under the section's name
3. Add a card for it to `docs/home.md` – copy one of the cards and change its title, link and text

To show a picture on each section card, as in the [guide with image cards](https://github.com/hibbitts-design/demo-docsify-open-publishing-starter-kit-guide):

1. In `docs/home.md`, change `card-list-rows` to `card-list-sections`
2. Add a picture line at the top of each card, such as `![](what-is-open-education/kevin-grieve-B8ciJlFvaBQ-unsplash.jpg ":no-zoom")` – each example section folder already has a picture to try

A few tips:

- Pictures go in the same folder as the page that shows them, and an italic line right below a picture works as its caption
- Learning Objectives and other boxes are callouts, such as `> [!TIP]` – there's also `[!NOTE]`, `[!IMPORTANT]`, `[!WARNING]` and `[!CAUTION]`
- The home page hides the sidebar with the `<style>` line at its end – copy that line to any other page that isn't part of the reading order
- Returning readers see a **Continue reading** link on the home page, right above the section cards, to the last page they read – remove the Keep My Place line in `docs/index.html` to turn it off
- On phones, Previous/Next stay in a bar at the bottom of the screen – remove `class="sticky-pagination"` from the `<html>` tag in `docs/index.html` to turn it off

> [!NOTE]
> For a site with more than one guide, see the [multiple guides example](https://github.com/hibbitts-design/demo-docsify-open-publishing-starter-kit-multiple-guides), with a Guides page and a Sample Guide.

🗂 Variations
---
Each variation is built on this kit and is a template of its own – open its demo to see it, or start your own site from its template, as in the Quickstart below:

- **Dark** – a dark theme · [Demo](https://hibbitts-design.github.io/demo-docsify-open-publishing-starter-kit-dark/) · [Template](https://github.com/hibbitts-design/demo-docsify-open-publishing-starter-kit-dark)
- **Dark Mode Auto** – light or dark, following the reader's system setting · [Demo](https://hibbitts-design.github.io/demo-docsify-open-publishing-starter-kit-dark-mode-auto/) · [Template](https://github.com/hibbitts-design/demo-docsify-open-publishing-starter-kit-dark-mode-auto)
- **Coverpage** – a full-screen cover before the guide · [Demo](https://hibbitts-design.github.io/demo-docsify-open-publishing-starter-kit-coverpage/) · [Template](https://github.com/hibbitts-design/demo-docsify-open-publishing-starter-kit-coverpage)
- **Guide with image cards** – a picture on each section card · [Demo](https://hibbitts-design.github.io/demo-docsify-open-publishing-starter-kit-guide/) · [Template](https://github.com/hibbitts-design/demo-docsify-open-publishing-starter-kit-guide)
- **Multiple guides** – a Guides page with a card for each guide · [Demo](https://hibbitts-design.github.io/demo-docsify-open-publishing-starter-kit-multiple-guides/) · [Template](https://github.com/hibbitts-design/demo-docsify-open-publishing-starter-kit-multiple-guides)
- **Blog** – a blog, with a card for each post · [Demo](https://hibbitts-design.github.io/demo-docsify-open-publishing-starter-kit-blog/) · [Template](https://github.com/hibbitts-design/demo-docsify-open-publishing-starter-kit-blog)
- **Multilanguage** – the site in English and French · [Demo](https://hibbitts-design.github.io/demo-docsify-open-publishing-starter-kit-multilanguage/) · [Template](https://github.com/hibbitts-design/demo-docsify-open-publishing-starter-kit-multilanguage)

🚀 GitHub Pages Quickstart
---
**Pre-flight Checklist**  

1. GitHub account

**Installation and Deployment**

1.  Sign in to [GitHub](https://github.com) if you have not already done so

2. Tap **Use this template** on the source repository (upper-right green button) and then choose **Create a new repository**
![ Docsify Open Publishing Starter Kit - Install Page 1](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-op-install-1.png)

3. Choose the name for your new repository to contain the copied site files and then tap **Create repository from template**
![ Docsify Open Publishing Starter Kit - Install Page 2](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-op-install-2.png)

4. Go to **Settings** of your newly created repository, tap the **Pages** tab (on the left-hand side), choose **main branch**, then **docs folder** and finally tap the **Save** button (see more details in the [Docsify documentation](https://docsify.js.org/#/deploy?id=github-pages))
![ Docsify Open Publishing Starter Kit - Install Page 3](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-op-install-3.png)

5. And you're done! (view your new site using the provided URL on the **Pages** tab - it can take up to 10 minutes for your site to be initially available)
![ Docsify Open Publishing Starter Kit - Install Page 4](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-op-install-4.png)

Do you use GitLab? You can also use Docsify with [GitLab Pages](https://docsify.js.org/#/deploy?id=gitlab-pages)!

✏️ Editing Your Docsify Site Pages on GitHub
---  

1. Go to the Docsify Markdown (.md) page in the `docs` folder of your repository you want to edit
![ Editing Your Docsify Site Pages 1](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-page-edit-1.png)

2. Tap the **Pencil Icon** (top left-hand toolbar area) to start the editor
![ Editing Your Docsify Site Pages 2](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-page-edit-2.png)

3. Scroll down to the bottom of the page and tap the **Commit changes** button to save your changes
![ Editing Your Docsify Site Pages 3](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-page-edit-3.png)

[Learn more about creating pages in Docsify.](https://docsify.js.org/#/more-pages)

🔗 Activating the “Edit this Page” on Your Docsify Site
---   

1. At the top-level of your GitHub Repository copy the URL
![ Docsify Open Publishing Starter Kit - “Edit this Page” Link 1](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-op-gitlink-1.png)

2. Tap on the **docs** folder
![ Docsify Open Publishing Starter Kit - “Edit this Page” Link 2](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-op-gitlink-2.png)

2. Tap on the **index.html** file
![ Docsify Open Publishing Starter Kit - “Edit this Page” Link 3](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-op-gitlink-3.png)

3. Tap the **Pencil Icon** (top left-hand toolbar area) to start the editor
![ Docsify Open Publishing Starter Kit - “Edit this Page” Link 4](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-op-gitlink-4.png)

4. Find the line `var gitLinkRepoURL = '';` and enter the URL of your own GitHub Repository between the two quotes (replace `github.com` with `github.dev` to use the GitHub.dev web-based editor currently in Beta) and then scroll down to the bottom of the page and tap the **Commit changes** button to save your changes
![ Docsify Open Publishing Starter Kit - “Edit this Page” Link 5](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-op-gitlink-5.png)

To remove the “Edit this Page” link on your Docsify site, restore the value of `gitLinkRepoURL` to `''`.

To link each page to its Markdown instead, shown as plain text in the browser, change `var editThisPageLinkTo = 'edit';` to `'markdown'` and the link's text in `editThisPageLinkText`, such as to `'This page as Markdown (.md)'`. Enter your repository's URL as your browser shows it, starting with `https://github.com/` or `https://codeberg.org/`. After a page changes, GitHub can take a few minutes to show its latest Markdown.

To have one link to your repository itself on every page instead, such as for authors to get to its files, change `var editThisPageLinkTo = 'edit';` to `'repo'` and the link's text in `editThisPageLinkText`, such as to 'Guide files on GitHub'. The link shows a folder (📁) in place of the memo (📝).

💻 Locally Editing Your Docsify Site Pages
---  

**Editing Your Docsify Site Pages on Your Desktop**
1. Tap **Code** on your repository (upper-right green button)
2. Choose **Open Desktop** and follow the prompts, installing [GitHub Desktop](https://desktop.github.com/) if not already present
3. You will now be able to edit your Docsify site (in the `docs` folder) using the desktop editor of your choice (e.g. [Atom](https://atom.io/))
4. Use GitHub Desktop to push any changes to your repository.  

[Learn more about using GitHub Desktop](https://help.github.com/en/desktop/contributing-to-projects/committing-and-reviewing-changes-to-your-project).

You can also clone (i.e download) a copy of your repository to your computer and [run Docsify locally](https://docsify.js.org/#/quickstart) to preview your site. See the below video for details.

🧩 Using your Docsify Page Content with Other Systems
---  

![ Docsify Open Publishing Page Ready for Embedding](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-op-ready-for-embedding.png)
_Figure 2. Docsify Open Publishing page ready for embedding or linking as standalone content_

The optional `embedded` (all lowercase) URL parameter hides a site’s sidebar for seamlessly embedding Docsify page content within another platform such as Canvas LMS, Moodle, Microsoft Teams or being displayed in an existing or new Browser tab. The parameter `standalone` is supported as an alias for `embedded`.

To only display Docsify page content, add the following to a Docsify page URL:

`?embedded=true`

Example standard Docsify page:  
https://hibbitts-design.github.io/demo-docsify-open-publishing-starter-kit/#/  

Example Docsify page displaying only page content (i.e., no sidebar is shown):  
https://hibbitts-design.github.io/demo-docsify-open-publishing-starter-kit/#/?embedding=true  

Embedded pages are light, as most LMSs are, even when the site follows each reader's light or dark setting. If your LMS has a dark mode, add `&dark-mode=auto`, such as `?embedded=true&dark-mode=auto`.

To optionally show a page Table of Contents (based on included Headers), use the following:

`?embedded=true&toc=true`

Example Docsify page displaying only page content:  
https://hibbitts-design.github.io/demo-docsify-open-publishing-starter-kit/#/what-is-open-education/a-spectrum-of-openness?embedding=true  

Example Docsify page displaying only page content with a page Table of Contents included:  
https://hibbitts-design.github.io/demo-docsify-open-publishing-starter-kit/#/what-is-open-education/a-spectrum-of-openness?embedding=true&toc=true  

To optionally override the hiding of the navbar when displaying only page content, use the following:

`?embedded=true&navbar=true`

Example Docsify page displaying only page content:  
https://hibbitts-design.github.io/demo-docsify-open-publishing-starter-kit/#/what-is-open-education/a-spectrum-of-openness?embedded=true  

Example Docsify page displaying only page content with the navbar still displayed:  
https://hibbitts-design.github.io/demo-docsify-open-publishing-starter-kit/#/what-is-open-education/a-spectrum-of-openness?embedded=true&navbar=true  

To optionally hide the 'Edit this Page' link, use the following:

`?embedded=true&hidegitlink=true`

Example Docsify page displaying only page content:  
https://hibbitts-design.github.io/demo-docsify-open-publishing-starter-kit/#/what-is-open-education/a-spectrum-of-openness?embedding=true  

Example Docsify page displaying only page content with the 'Edit this Page' link hidden:  
https://hibbitts-design.github.io/demo-docsify-open-publishing-starter-kit/#/what-is-open-education/a-spectrum-of-openness?embedding=true&hidegitlink=true  

To optionally show the footer ('_footer.md' file), use the following:

`?embedded=true&footer=true`

Example Docsify page without footer:  
https://hibbitts-design.github.io/demo-docsify-open-publishing-starter-kit/#/?embedded=true  

Example Docsify page with footer shown:  
https://hibbitts-design.github.io/demo-docsify-open-publishing-starter-kit/#/?embedded=true&footer=true  

The footer is read from the page's own folder, so in a site with folders, such as the example guide's sections, each folder needs its own copy of `_footer.md` for the footer to show on its pages.

🖼 Presenting your Docsify Page Content as Standalone Webpages
---  

In addition to using URL parameters when embedding Docsify page content into other systems, it is possible to permanently display all pages as standalone, and to also always display a page Table of Contents.

**To Display all Pages as Standalone**
1. Open the `index.html` file for editing.
2. Locate the line `var standalone = false;` and change it to `var standalone = true;`.
3. Save the `index.html` file and reload site.

**To Display Page Table of Contents**
1. Open the `index.html` file for editing.
2. Locate the line `var ToC = false;` and change it to `var showToC = true;`.
3. Save the `index.html` file and reload site.

Please note a page must have a series of Headings (#, ##, ###) for the Table of Contents to be displayed correctly.

❛❜ Setting the Name of your Docsify Site 
---  

1. Open the `index.html` file for editing.
2. Locate the line `<title>Open Education Essentials</title>` and change the text between the title tags to be displayed as the site name on the Browser tab
3. Locate the line `name: 'Open Education Essentials',` and change the text between the quotes to be displayed as the site name at the top of the Docsify Sidebar
4. Save the `index.html` file and reload site.

🧭 AI Use of Your Pages
---

Your pages' Markdown files are public at your site's address. To point AI tools to them, add an `llms.txt` file to the `docs` folder; to ask AI crawlers not to use your pages, add a `robots.txt` file there instead. Either takes effect once your site has its own domain, as AI tools look for them only at its top level. The [Docsify Site Starter](https://docsify-site-starter.hibbittsdesign.org/) can make either one when you start a new site.

📚 Docsify and Markdown Resources
---
**Docsify**  
[Docsify Documentation](https://docsify.js.org/#/?id=docsifyg)  
[Docsify Basics by MichaelCurrin](https://michaelcurrin.github.io/docsify-js-tutorial/#/?id=docsify-basics)  

**Markdown**  
[Markdown Here Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Here-Cheatsheet)  
[Markdown Guide](https://www.markdownguide.org/)  

Drafting with help from a generative AI tool? Markdown is the plain text these tools already use, so a draft drops straight in and stays easy to edit by hand. Ask it to reply in Markdown, then assess and modify as required before adding it to a page's `.md` file in the `docs` folder.

💡 Content Display Tips and Techniques
---
**Including Code Blocks**  
Using [Prismjs](https://prismjs.com/) code blocks with syntax highlighting is supported for the languages [included with Docsify](https://docsify.js.org/#/language-highlight?id=language-highlighting) and as well Bash, Go, Java, Kotlin, PHP, Python and Swift. To embed a code block use the Markdown standard of triple backticks and start the block with the name of the language, for example to embed a block of Javascript code with syntax highlight the following would be used:

<pre>
```javascript
function test() {
  console.log("Hello world!");
}
```
</pre>
Which would then appear as:
```javascript
function test() {
  console.log("Hello world!");
}
```

**Displaying Images in a Grid**  
3 or more images can be transformed into a responsive grid gallery by including them in lists. For example:
```markdown
- ![image1](path/to/image1.jpg)
- ![image2](path/to/image2.jpg)
- ![image3](path/to/image3.jpg)
```

🧰 Useful Markdown CSS Classes
---

`accordion`

```html
<div class="accordion">

<details>
  <summary>Topic One</summary>
  
  Topic one details here.
  
</details>

<details>
  <summary>Topic Two</summary>
  
  Topic two details here.
  
</details>

</div>
```

`announcement`  
When the Docsify v5 theme is enabled, to style Blockquotes similarly to the default Docsify-This style.  

```html
<blockquote class="announcement">
  <h2>What’s Happening This Week</h2>
  <h3>How to explore the problem space?</h3>
  <h4>Important Reminders</h4>
  <ul>
    <li><a href="#">Journey Map</a> assignment <span class='badge'> Tue Jun 12th 11:59pm PDT</span></li>
    <li><a href="#">Course Reflection Log</a> assignment <span class='badge'> Fri Aug 3rd 11:59pm PDT</span></li>
  </ul>

  <h4>Required Reading</h4>
  <ul>
    <li>
      <a href="https://www.smashingmagazine.com/2014/10/the-skeptics-guide-to-low-fidelity-prototyping/">
        The Skeptic’s Guide To Low-Fidelity Prototyping
      </a>
    </li>
  </ul>

  <p>
    <a href="https://canvas.sfu.ca/courses/3703/quizzes/10787" class="button primary">
      Required Reading Quiz due Jun 4th
    </a>
  </p>
</blockquote>
```

`badge`  

```html
<span class='badge'> Tue Jun 12th 11:59pm PDT</span>
```

```html
<span class='badge' style='--badge-bg-color: #0164db;'> Tue Jun 12th 11:59pm PDT</span>
```

```html
<span class='badge' style='--badge-bg-color: #e7c500; --badge-text-color: #000;'> Tue Jun 12th 11:59pm PDT</span>
```

```html
<span class='badge'> [Tue May 16 2:30pm PT](https://www.timeanddate.com/worldclock/fixedtime.html?msg=CMPT-363+Blackboard+Mini-lectures+and+Activities&iso=20220516T1430&p1=256&ah=1&am=50)</span>  
```

`banner-image` (cropped to height of 250px on large screens, 125px on small screens)  

```markdown
![UX - User Experience](images/12650723674_d5c85af332_k.jpg ':class=banner-image')
```

`banner-tall-image` (cropped to height of 350px on large screens, 175px on small screens)  

```markdown
![UX - User Experience](images/12650723674_d5c85af332_k.jpg ':class=banner-tall-image')
```

`button`  

```markdown
[Required Reading Quiz due Jun 4th](https://canvas.sfu.ca/courses/3703/quizzes/10787 ':class=button')
```

`button-rounded`  

```markdown
[Required Reading Quiz due Jun 4th](https://canvas.sfu.ca/courses/3703/quizzes/10787 ':class=button-rounded')
```

`button-secondary`  

```markdown
[Required Reading Quiz due Jun 4th](https://canvas.sfu.ca/courses/3703/quizzes/10787 ':class=button-secondary')
```

`button-rounded-secondary`  

```markdown
[Required Reading Quiz due Jun 4th](https://canvas.sfu.ca/courses/3703/quizzes/10787 ':class=button-rounded-secondary')
```

`card`

```html
<div class="card">

  ## [Card Title](#)
  ![Card Image](images/example.jpg)
  Card content goes here.

</div>
```

Add `<!-- {docsify-ignore} -->` after a card's title to keep it out of the sidebar's list of page headings.

`card-list`

```html
<div class="card-list">
 <div class="card">

 ## [Blog Post Title Link](#)
 ![Blog Post Image](images/mountain.jpg)

 Blog post preview text goes here with more details about the content.  

 Jan 1, 1970. 

 [Read More](# ":class=navpill")

 </div>
 <div class="card">

 ## [Another Blog Post](#)
 ![Blog Post Image](images/forest.jpg)

 Another blog post preview with different content.  

 Jan 1, 1970. 

 [Read More](# ":class=navpill")
    
 </div>
</div>
```

`card-list-guides` / `card-list-courses` / `card-list-sections` (three cards in a row, for a list of guides, a list of courses or a guide's sections; for just two cards, use `card-list`)

```html
<div class="card-list-guides">
 <div class="card">

 ![First Guide](images/example.jpg)

 ## [First Guide](#)

 A short guide to getting started.

 </div>
 <div class="card">

 ![Second Guide](images/example.jpg)

 ## [Second Guide](#)

 Another guide.

 </div>
 <div class="card">

 ![Third Guide](images/example.jpg)

 ## [Third Guide](#)

 One more guide.

 </div>
</div>
```

`card-list-rows` (one card per row, for cards without images, such as a guide's sections)

```html
<div class="card-list-rows">
 <div class="card">

 ## [First Section](#)

 A short description of this section.

 </div>
 <div class="card">

 ## [Second Section](#)

 </div>
</div>
```

`card-lines-2` / `card-lines-3` (add to any card list to trim each card's text to two or three lines)

```html
<div class="card-list card-lines-2">
 <div class="card">

 ![First Guide](images/example.jpg)

 ## [First Guide](#)

 A short guide to getting started.

 </div>
 <div class="card">

 ![Second Guide](images/example.jpg)

 ## [Second Guide](#)

 A longer description, trimmed to two lines so the cards stay a similar size.

 </div>
</div>
```

`card-titles-plain` (add to any card list to show each title in the text colour, underlined only on hover – the whole card stays one link)

```html
<div class="card-list card-titles-plain">
 <div class="card">

 ## [Getting Started](#)

 Set up your first site in a few minutes.

 </div>
 <div class="card">

 ## [Guides](#)

 Publish your site and update it later.

 </div>
</div>
```

`card-icons-above` (add to any card list to put each title's icon on its own line above the title, a little larger – without it, the icon sits beside the title)

```html
<div class="card-list card-icons-above">
 <div class="card">

 ## [:fas fa-rocket: Getting Started](#)

 Set up your first site in a few minutes.

 </div>
 <div class="card">

 ## [:fas fa-book: Guides](#)

 Publish your site and update it later.

 </div>
</div>
```

`card-rounded`

```html
<div class="card-rounded">

  ## [Card Title](#)
  ![Card Image](images/example.jpg)
  Card content goes here.

</div>
```

`embedly-card` (for linked article previews, embedded slides/videos, etc.)  

```markdown
<a class="embedly-card" data-card-controls="0" data-card-align="left" href="https://blog.prototypr.io/defining-usability-e7bf42e8abd0">Defining usability</a>
```

`header-image-fade` (suggested width of 1200px to 2000px)  

```markdown
![Photo of Mountain](images/mountain.jpg ':class=header-image-fade')
```

`header-image-fade-full-width` (suggested size of 1200px to 2000px, and display of Table of Contents is not available)  

```markdown
![Photo of Mountain](images/mountain.jpg ':class=header-image-fade-full-width')
```

`header-image-full-width` (suggested size of 1200px to 2000px width and 400px to 600px height, and display of Table of Contents is not available)  

```markdown
![Photo of Mountain](images/mountain.jpg ':class=header-image-full-width')
```

`header-tall-image-full-width` (suggested size of 1200px to 2000px width and 400px to 600px height, and display of Table of Contents is not available)  

```markdown
![Photo of Mountain](images/mountain.jpg ':class=header-tall-image-full-width')
```

`header-image-full-width-headings-overlay` (Suggested size of 1200px to 2000px width and 400px to 600px height, and display of Table of Contents is not available)

```markdown
![Photo of Mountain](images/mountain.jpg ":class=header-image-full-width-headings-overlay")

# Page Title
```

`header-tall-image-full-width-headings-overlay` (Suggested size of 1200px to 2000px width and 400px to 600px height, and display of Table of Contents is not available)

```markdown
![Photo of Mountain](images/mountain.jpg ":class=header-tall-image-full-width-headings-overlay")

# Page Title
```

`image-75` (scale image to 75%)

```markdown
![Photo of Mountain](images/mountain.jpg ':class=image-75')
```

`image-50` (scale image to 50%)

```markdown
![Photo of Mountain](images/mountain.jpg ':class=image-50')
```

`image-25` (scale image to 25%)

```markdown
![Photo of Mountain](images/mountain.jpg ':class=image-25')
```

`image-75-border`

```markdown
![Photo of Mountain](images/mountain.jpg ':class=image-75-border')
```

`image-50-border`

```markdown
![Photo of Mountain](images/mountain.jpg ':class=image-50-border')
```

`image-25-border`

```markdown
![Photo of Mountain](images/mountain.jpg ':class=image-25-border')
```

`image-border`

```markdown
![Photo of Mountain](images/mountain.jpg ':class=image-border')
```

`image-border-rounded`

```markdown
![Photo of Mountain](images/mountain.jpg ':class=image-border-rounded')
```

`navpill`

```markdown
[GitHub](https://github.com/hibbitts-design/docsify-this ':class=navpill')
```

```html
<a class="navpill" href="https://github.com" target="_blank"><i class="fab fa-github fa-fw"></i>GitHub</a>
```

`responsive`

```html
<img src="https://raw.githubusercontent.com/hibbitts-design/publishing-with-docsify-this/main/images/docsify-this-web-page-builder.jpg" width="910" height="682" class="responsive image-border" alt="Docsify-This Web Page Builder">
```

`row` & `column`  

```html
<div class="row">
<div class="column">

Lorem ipsum dolor sit amet, consectetur adipiscing elit.

</div>
<div class="column">

Lorem ipsum dolor sit amet, consectetur adipiscing elit.

</div>
</div>
```

```html
<div class="row reverse-columns">
<div class="column">

Lorem ipsum dolor sit amet, consectetur adipiscing elit.

</div>
<div class="column">

Lorem ipsum dolor sit amet, consectetur adipiscing elit.

</div>
</div>
```

```html
<div class="row">
<div class="column">

Lorem ipsum dolor sit amet, consectetur adipiscing elit.

</div>
<div class="column-right">

Lorem ipsum dolor sit amet, consectetur adipiscing elit.

</div>
</div>
```

`video-container-4by3`  

```html
<div class="video-container-4by3"><div class="video-container-16by9"><iframe width="560" height="315" src="https://www.youtube.com/embed/lJIrF4YjHfQ"></iframe></div>
```

`video-container-16by9`  
Automatically added to all iFrames with the source domains 'youtube.com' or 'docs.google.com'.  
```html
<div class="video-container-16by9"><iframe width="560" height="315" src="https://www.youtube.com/embed/lJIrF4YjHfQ"></iframe></div>
```

🎨 Visual Customization
---

A Docsify Open Publishing Starter Kit site can be visually customized using CSS within the `custom.css` file located in the folder `docs/assets/css`. Using this file new Markdown CSS classes can be defined.

CSS:  
```css
.markdown-section .mybutton, .markdown-section .mybutton:hover {
  cursor: pointer;
  color: #CC0000;
  height: auto;
  display: inline-block;
  border: 2px solid #CC0000;
  border-radius: 4rem;
  margin: 2px 0px 2px 0px;
  padding: 8px 18px 8px 18px;
  line-height: 1.2rem;
  background-color: white;
  font-family: -apple-system, "Segoe UI", "Helvetica Neue", sans-serif;
  font-weight: bold;
  text-decoration: none;
}
```

Markdown:  
```markdown
[Required Reading Quiz due Jun 4th](https://canvas.sfu.ca/courses/3703/quizzes/10787 ':class=mybutton')
```

Docsify theme settings can also be configured, as seen in the examples provided in the default `custom.css` file.

CSS:  
```css
:root {
    --link-color: #0F6CBF!important;
}
*/
```

It is also possible for dual CSS styling to be configured, with CSS applied to when viewing the site (with overriding custom CSS included in a `STYLE` tag in the `_sidebar.md` file) and then other CSS settings within the `custom.css` file applied to when viewing standalone pages (i.e. `?embedded=true`)

CSS in Sidebar file (`_sidebar.md`):  
```css
<style>
  :root {
    --link-color: #CC0633;
    --link-text-decoration: none;
    --link-text-decoration--hover: underline;
  }
</style>
```

🌐 Using MAMP to View Docsify Sites Locally
---

An alternative to installing Docsify locally (as described following this section) is to use MAMP to view your Docsify sites locally on your own computer.

1. Download [MAMP](https://www.mamp.info/)
2. Move your local Docsify site to the **htdocs** folder of MAMP
3. Turn MAMP on, tap **WebStart** and then tap **My Website**
4. Tap on the folder containing your local Docsify site and then tap on the **docs** folder

📼 Video Walkthrough of Local Docsify Install/Config
---
[![Generating Documentation Sites with GitHub and Docsify - Alysson Alvaran](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/youtube.png)](https://www.youtube.com/watch?v=TV88lp7egMw)  
_Video 1. Generating Documentation Sites with GitHub and Docsify - Alysson Alvaran_

🙇‍Credits and Special Thanks
---
All past and current Docsify.js.org maintainers and contributors.
