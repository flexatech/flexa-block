
=== Flexa Block – Blocks, Page Builder & AI Agents (MCP) ===
Contributors: flexatech
Tags: blocks, block editor, fse, container, layout
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 2.0.3
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Lightweight, customizable blocks for building WordPress sites, plus an optional MCP module so AI agents can read your design and draft pages.

== Description ==
Flexa Block is a growing collection of modern Gutenberg blocks designed to help you build beautiful WordPress websites faster.

Instead of installing multiple block plugins, Flexa Block focuses on providing carefully crafted, lightweight, and highly customizable blocks that integrate naturally with the WordPress Block Editor.

📌 [**DEMO**](https://flexablock.com/)

**Features**

* Lightweight and performance-focused
* Native Gutenberg experience
* Front-end inline editing — click text on the live page and edit it in place
* Optional MCP module, so an AI client you connect can read your design and draft pages
* Responsive by default
* Clean and modern design
* Highly customizable
* No unnecessary bloat
* Regular updates

**Front-end inline editing**

Fixing a typo no longer means opening the Block Editor. On the live page, logged-in users who can edit the post simply click the text, type, and save — the change is written straight back to the block, so your layout, styling and generated CSS stay exactly as they were. Every edit is recorded as a note on the post, and you decide from the settings page whether inline editing is on, which roles may use it, and which blocks it applies to.

**AI agents (MCP)**

Flexa Block can expose a few tools to an AI client over the Model Context Protocol, so an assistant you already use can look at how your site is designed and draft a page from one of your presets. It is off by default, and while it is off the plugin registers nothing and answers nothing.

Switching it on takes a confirmation, and three further toggles decide what is possible: reading (your design settings, your presets, and the block structure of a page), drafting (creating a page from a preset, and changing the fields of a draft made that way), and editing (changing the title, text, links and email addresses in blocks of a page, including one you edited yourself; off by default). Nothing is ever published by an agent and a published page is never changed directly: changes to one go onto a draft copy, and only you can apply that copy to the live page. Layout and styling are never touched, every edit is kept as a revision, and the agent acts as a WordPress user you create for it, so it can do nothing that user cannot do. Revoking that user's application password cuts access off immediately.

This needs WordPress 7.0 or newer, which is where the Abilities API lives, and the free MCP Adapter plugin, which owns the server, the transport and the authentication. Without either, the panel says so and the switch stays unavailable. Every call is recorded on the **Flexa Block → AI agents** screen under Recent activity: who called which tool, on which page, and how it ended. Setup instructions and the clients that have been tested are in `docs/mcp-setup.md` in the source repository at https://github.com/flexatech/flexa-block

Whether you're building landing pages, business websites, blogs, or eCommerce stores, Flexa Block helps you create professional layouts with less effort.

More blocks and advanced features will be added in future releases.

**Source code for compiled JavaScript and CSS**

The plugin ships with minified/compiled JavaScript and CSS in `build/`. The human-readable source code (`src/`), together with the build tooling used to generate those assets, is **publicly available** and maintained at:

https://github.com/flexatech/flexa-block

The assets are built with npm and @wordpress/scripts (webpack). To build them yourself:

1. Install dependencies: `npm install`
2. Build production assets: `npm run build` (or `npm start` for a watched dev build)

This regenerates everything in `build/` from the source in `src/`.

== External services ==

This plugin can connect to the third-party services listed below. Each is optional and is only contacted for the specific block that uses it; if you do not use that block, no request is made.

**Facebook Graph API (Facebook Feed block)**

The Facebook Feed block displays posts from a Facebook Page. When the block is present on a page (and in the editor while you configure it), the plugin sends a request from your server to the Facebook Graph API (`https://graph.facebook.com/`) containing the Page ID and the Page access token you enter in the plugin settings, in order to retrieve the Page's recent posts, images and engagement counts. Responses are cached to reduce the number of requests. The access token is stored on your server and is never exposed to visitors' browsers. This service is provided by Meta Platforms, Inc.
Terms of Service: https://developers.facebook.com/terms/
Privacy Policy: https://www.facebook.com/privacy/policy/

**Instagram Graph / Basic Display API (Instagram Feed block)**

The Instagram Feed block displays media from an Instagram account. When the block is present on a page (and in the editor while you configure it), the plugin sends a request from your server to the Instagram API (`https://graph.instagram.com/`) containing the access token you enter in the plugin settings, in order to retrieve the account's recent media. Responses are cached to reduce the number of requests. The access token is stored on your server and is never exposed to visitors' browsers. This service is provided by Meta Platforms, Inc.
Terms of Service: https://www.instagram.com/about/legal/terms/
Privacy Policy: https://privacycenter.instagram.com/policy/

**Google Maps (Google Map block)**

The Google Map block embeds an interactive map for a location you specify. When a page containing the block is viewed, the visitor's browser loads a Google Maps embed (`https://www.google.com/maps/embed/` when you supply a Google Maps Embed API key, otherwise `https://maps.google.com/maps`) with the location and zoom level configured on the block. This means the visitor's browser connects to Google to display the map. This service is provided by Google LLC.
Terms of Service: https://cloud.google.com/maps-platform/terms
Privacy Policy: https://policies.google.com/privacy

**YouTube (Video Popup block)**

When the Video Popup block is set to a YouTube video, the visitor's browser loads a preview thumbnail from YouTube (`https://img.youtube.com/`) when the page is viewed, and — after the visitor clicks play — an embedded player from YouTube (`https://www.youtube.com/embed/`). Only the video ID you configure on the block is sent; no personal data is transmitted by the plugin. This means the visitor's browser connects to YouTube to display the thumbnail and player. This service is provided by Google LLC.
Terms of Service: https://www.youtube.com/t/terms
Privacy Policy: https://policies.google.com/privacy

**Vimeo (Video Popup block)**

When the Video Popup block is set to a Vimeo video, the visitor's browser loads an embedded player from Vimeo (`https://player.vimeo.com/`) after the visitor clicks play. Only the video ID you configure on the block is sent; no personal data is transmitted by the plugin. This means the visitor's browser connects to Vimeo to display the player. This service is provided by Vimeo, Inc.
Terms of Service: https://vimeo.com/terms
Privacy Policy: https://vimeo.com/privacy

**User-supplied RSS feed (RSS Feed block)**

The RSS Feed block fetches and displays entries from an RSS/Atom URL that you enter into the block. No fixed third-party service is involved — the plugin only requests the exact feed URL you configure — but be aware that this causes your server to make an outgoing request to that URL.

**Deactivation feedback (Flexa Product Intelligence)**

When you go to deactivate Flexa Block on the Plugins screen, a short optional survey asks why. It is served by Flexa's product intelligence service at `https://product-intelligence.flexacommerce.com`. It runs only in the admin, on `wp-admin/plugins.php`, never on the front end, and never blocks or delays deactivation. What is sent, and when:

* On opening the Plugins screen: a request to `/api/v1/config` (product slug and tier) to load the survey configuration. The response is cached for 6 hours.
* When you deactivate or interact with the survey: the reason you pick and any optional message you type, sent to `/api/v1/deactivations`, `/api/v1/events`, `/api/v1/feedback`, `/api/v1/feature-requests` and `/api/v1/recovery-events`.

Every request includes an anonymous per-site identifier (a random UUID), the plugin version and tier, and by default your WordPress version, PHP version and locale. No email, site domain, user identity or raw IP is collected. To stop sending environment data, use `add_filter( 'flexa-block/deactivation_survey/config', function ( $c ) { return array( 'collect_environment' => false ) + $c; } );`. To disable the survey entirely, use `add_filter( 'flexa-block/deactivation_survey/enabled', '__return_false' );`.
Terms of Service: https://flexacommerce.com/pages/terms
Privacy Policy: https://flexacommerce.com/pages/privacy

== Privacy and data flow ==

The MCP module described above is the one part of this plugin that hands your content to software you choose rather than to us. It is off unless you switch it on. What follows applies only while it is on.

**Where the data goes.** Nothing is sent anywhere by this plugin. An AI client you connect makes requests to your own site, authenticated as a WordPress user you created for it, and the answers go back to that client. Which client that is, where it runs, and what it does with an answer are decisions you make when you connect it. If the client is a hosted AI service, then the content of the tool calls you allow reaches that service, under that service's terms and privacy policy, not ours.

**What a client can receive.** With reading on: your site's design tokens and settings, the list of page presets available, and the block structure of a post or page it names, including the text stored in those blocks. With drafting on: the schema of a preset, confirmation of a page it created, and the field values of a draft it updates. With editing on: the editable text, link and email fields of the blocks on a page it names. Nothing else is offered. There is no tool for users, orders, comments, options or files.

**What bounds it.** The account's role. The tools check WordPress capabilities on every call, so an agent reaches exactly what that user could reach by signing in. Note that MCP Adapter also serves tools registered by WordPress itself and by other active plugins, which the Flexa toggles do not govern; on a WooCommerce site, for example, an Editor account can reach WooCommerce's own product and order tools. Give the client a dedicated account with the lowest role that fits. The write side also has hourly limits per user: 10 drafted pages, 30 draft updates, 30 edits to existing pages, and 120 calls to each of the two preset tools. Past that, a call is refused until the hour turns over.

**What is stored on your site.** The activity log on the **Flexa Block → AI agents** screen keeps, for each call, the time, the user ID and login, the tool name, the post ID, the outcome, and an identifier that groups the calls made in one request. It keeps no page content, no values an agent sent, no prompts and no credentials. Rows are kept for 30 days and swept daily, and the most recent 500 are held; both are adjustable with a filter. Uninstalling the plugin deletes the log along with the rest of its settings.

== Installation ==

1. Upload the plugin files to `/wp-content/plugins/flexa-block`, or install
   through the WordPress **Plugins** screen.
2. Activate the plugin through the **Plugins** screen.
3. Open **Flexa Block** from the admin sidebar (below Settings).

== Frequently Asked Questions ==

= Do I need to know how to code to use Flexa Block? =
No. Everything is controlled through the WordPress Block Editor. Just insert a block, adjust settings in the sidebar, and publish.

= Which WordPress themes does Flexa Block support? =
Flexa Block works with any theme that supports the Block Editor, including classic themes and Full Site Editing (FSE) themes.

= What blocks are included? =
Version 1.0.4 ships with a growing library of blocks, including: Container, Button, Heading, Image, Countdown, FAQ (with optional FAQPage schema), Social Icons, Grid, Testimonial, Separator, Text, Counter, Info Box, Slides, Social Share, Table of Contents, Before / After, Breadcrumb, Steps, Tabs, Video Popup, Comparison Table, Google Map, Images Gallery, Banner, CTA, a Subscribe Form, Pricing Table, Team Member, Post Grid, Post Filter, Progress Bar, Timeline, Icon, Icon List, Lottie Animation, Modal, Star Rating, Notice, Data Table, Taxonomy, RSS Feed, Facebook Feed, Instagram Feed and twelve WooCommerce single-product blocks. All blocks include skeleton inserter previews and JavaScript translations. More blocks will be added in future releases.

= Can I edit content directly on the live page? =
Yes. When you are logged in and allowed to edit the post, Flexa's editable blocks become click-to-edit on the front end: click a heading, paragraph, button label, list item or table cell, type your change, and press Save in the toolbar that appears. The edit is saved into the block itself — markup, block settings and generated CSS are preserved — and logged as a note on the post.

= Which blocks can be edited from the front end? =
Thirty-five blocks, covering every block whose text you type in yourself: Heading, Text, Button, Table of Contents, Progress Bar, Before / After, Star Rating, Modal, Notice, Banner, CTA, Info Box, Testimonial, Team Member, Countdown labels, all eleven Subscribe Form field labels, FAQ, Tabs, Steps, Timeline, Pricing Table, Counter, Icon List, Comparison Table and Data Table. Blocks that show generated or fetched content (Post Grid, Breadcrumb, WooCommerce product blocks, feeds) are not inline-editable, since their text does not live in the block.

= Who is allowed to edit on the front end, and can I turn it off? =
Administrators always can; Editors are allowed by default. Open **Flexa Block → Editing** to switch inline editing off entirely, change which roles may use it, or disable it for individual blocks. Users still need the normal WordPress permission to edit that particular post.

= Will Flexa Block slow down my site? =
No. CSS is generated once at save time and cached per post. Only the styles actually used on a given page are loaded — there are no large catch-all stylesheets.

= Does Flexa Block support dark mode? =
Yes. The Container block integrates with a site-wide dark mode toggle, which you can enable or disable from the **Flexa Block** settings page in the admin.

= How do I disable a block I don't need? =
Go to **Flexa Block** in the admin sidebar and open the **Blocks** tab. You can toggle individual blocks off — disabled blocks are removed from the Block Editor inserter.

= Where are the plugin settings? =
In the WordPress admin sidebar, click **Flexa Block** (located below Settings). From there you can control dark mode, CSS specificity, and which blocks are active.

= Can an AI assistant use Flexa Block to change my site? =
Only if you switch it on, and only within limits you set. Open **Flexa Block → AI agents**, turn the module on, and decide whether an agent may read your site and whether it may draft pages. Reading is reading. Drafting creates a page from one of your presets and leaves it as a draft for you to review, and can change the fields of such a draft while it is still untouched; it cannot publish, and it cannot touch a published page or one you have edited yourself. A separate toggle, off by default, lets it change the title, text, links and email addresses in blocks of a page, including one you edited yourself. For a published page it works on a draft copy, which you open in the editor and apply with one button, or trash; the live page does not change until you do. Never layout or styling, never while you have the page open, and always with a revision you can restore. You can turn any of these off, or the whole module off, at any time.

= What does an AI client receive from my site? =
With reading on: your design settings, the list of presets, and the blocks of a page it asks about, including the text in them. With drafting on: a preset's fields, the page it created, and the field values of a draft it changes. With editing on: the editable fields of a page it names. Nothing else, and nothing about your users, orders, comments or files. The client is software you choose and connect, so whatever it receives goes wherever that client runs. The **Privacy and data flow** section above spells this out.

= Do I need anything else for the MCP module? =
WordPress 7.0 or newer, and the free MCP Adapter plugin from WordPress.org, which is what actually speaks the protocol. On an older WordPress, or without that plugin, the panel tells you what is missing and the module stays off. Setup steps and the clients that have been tested live in `docs/mcp-setup.md` in the source repository at https://github.com/flexatech/flexa-block

= Is there a Pro version? =
Yes. Flexa Block Pro adds additional blocks and advanced features. It works alongside this free plugin.

== Screenshots ==

1. Full pages built entirely with Flexa Block: a florist landing page, a shoe store home page, and the built-in starter-template browser.
2. A WooCommerce single-product page assembled from Flexa's product blocks: name, price, rating, image gallery, variation options, add to cart and the details tabs.
3. A contact page: a hero Banner block above the AJAX Subscribe Form, with contact details in Info Box cards.
4. A shoe store built with Flexa Block: the single-product page, a shop grid driven by the Post Filter, and a size guide using the Data Table block.
5. General settings: dark mode output options and the performance controls for the generated CSS.
6. The Blocks tab: enable or disable any of the bundled blocks, grouped by category and searchable.
7. Sample Data: import a ready-made example as a draft page, then open it in the editor or preview it on the front end.
8. Editing settings: turn front-end inline editing on or off, choose which roles may edit, and pick which blocks are editable.

== Credits ==

The photographs and illustrations shown in the plugin screenshots are for demonstration only and are not bundled with the plugin. They come from the following free sources, all of which permit commercial use:

* Photos from Pixabay, used under the Pixabay Content License: https://pixabay.com/service/license-summary/
* Photos from Unsplash, used under the Unsplash License: https://unsplash.com/license
* Photos from Pexels, used under the Pexels License: https://www.pexels.com/license/
* Some images were generated with ChatGPT (OpenAI); under OpenAI's Terms of Use, ownership of the generated images is assigned to the user.

== Changelog ==

= 2.0.3 =
* Tested with WordPress 7.2.
* Cleared a Plugin Check warning about a hook name. The hook was already prefixed, so nothing changes on your site.

= 2.0.2 =
* The plugin is now called "Flexa Block – Blocks, Page Builder & AI Agents (MCP)", and its short description mentions the optional MCP module. No code changes.

= 2.0.1 =
* Front-end editing grows up. Besides text, people allowed to edit a page can now change link addresses, pictures and their alt text (including gallery images and slide backgrounds), and icons, right on the page. Where a heading or a list row has no link yet, or a button has no icon, the toolbar offers to add one.
* Nothing is lost by accident: moving to another text, following a link or closing the tab with unsaved changes asks first, and every save can be undone for a few seconds. A save is refused, with an explanation, if someone changed the page in the meantime or has it open in the editor.
* Pasting from Word or Google Docs keeps only what the field can hold (bold, italic, line breaks, links where allowed), so what you see while editing is what gets saved.
* Edit history: every change is logged with who made it, when, and the text before and after, in a "Front-end edits" panel in the block editor and on the new **Flexa Block → Edit log** tab. Entries are kept for 30 days. Saves made in one sitting share a single restore point instead of one revision each.
* New, optional (off by default): send changes to published pages for review. Changes then go to a draft copy that visitors do not see until it is applied on the new **Flexa Block → Review** tab, which shows who changed what and updates on its own. You choose whether only administrators or anyone who can publish may apply changes, and whether people may apply their own. The edit log records who approved each change and when.
* Changing a header, footer or synced pattern from the front end now clears the page cache of Flexa Cache, WP Fastest Cache, WP Rocket, LiteSpeed Cache, W3 Total Cache, WP Super Cache, SiteGround Optimizer, Cache Enabler and Breeze, so every page shows the new version.
* Front-end editing works from the keyboard (Tab, Enter, Escape), is labelled for screen readers, and fits on phones.
* Dark mode is now off by default on new sites. Sites updating to this version keep their dark mode exactly as it was.

= 2.0.0 =
* New: an optional MCP module, so an AI client you connect can read how your site is designed, draft a page from one of your presets, and edit the text of existing pages. Off by default. Turning it on takes a confirmation, and separate toggles cover reading, drafting and editing (editing is off even after the module is on).
* An agent never publishes. It can change the fields of a draft it built while nobody has touched that draft, and with editing on it can change the title, text, links and email addresses in Flexa blocks of any page, never layout or styling. Every change is kept as a revision.
* A published page is never written to directly. Edits to one go onto a draft copy, which you review in the block editor and apply with one button; if the live page changed in the meantime, you are asked to confirm first.
* An agent acts as a WordPress user you create for it and can do nothing that user cannot do.
* Needs WordPress 7.0 or newer and the free MCP Adapter plugin. On anything older, or with the module off, this release changes nothing: the files are not even loaded.
* New: Recent activity on the **Flexa Block → AI agents** screen records each call, with the user, the tool, the page and the outcome. It stores no page content and no prompts, keeps rows for 30 days, and sweeps them daily.

= 1.0.16 =
* New: an introduction to Flexa FormFlow, our free form builder with a visual email designer and a workflow engine. It shows as a Dashboard notice and as a banner on the Flexa Block screen, and only while FormFlow is not already installed. Choosing "not interested" once hides it everywhere, permanently.
* The suggestion is coordinated with our other plugins. If another Flexa plugin is active, the Dashboard shows one card rather than one per plugin, and turning it down anywhere turns it down everywhere.

= 1.0.15 =
* Accessibility and SEO: every "Read more" button in Post Grid and RSS now carries the post or feed item title in its accessible name, so screen readers, voice control and site audits see which card each button belongs to. Previously a page of cards handed them a list of identical "Read more" links. The visible button text is unchanged.

= 1.0.14 =
* Sample Data: the bundled starter pages (Contact and SaaS Landing) now ship with a finished visual design instead of a plain layout. Each sample card has a single Preview action that opens the page on the front end, and removing an imported sample now asks you to confirm first.
* Admin: refreshed the dashboard with a cyan accent and rounded buttons, and added a Settings link next to the plugin on the Plugins screen.

= 1.0.13 =
* Fix: the deactivation feedback survey no longer opens more than one "Before you go" dialog. With several Flexa plugins active at once, each bundled its own copy of the survey script and every copy added a handler to the Deactivate link, so the dialog stacked and needed one click to dismiss each copy. Each Deactivate link now opens a single dialog.

= 1.0.12 =
* Hardened how block background images are written into generated CSS. Image URLs are now quoted and stripped of any characters that could break out of the CSS `url()` value, closing a potential CSS-injection path. Background and mask images render exactly as before.

= 1.0.11 =
* Added seven more WooCommerce single-product blocks (shown only when WooCommerce is active): Add to Cart (quantity field and button with your own label and cart icon, full normal/hover styling, and matching styling for variable-product attribute dropdowns), Product Description (the long description with an optional heading, styled body, links, nested headings/lists/tables, and an optional line clamp behind a Read more toggle), Product Excerpt (the short description, falling back to a trimmed long description, capped by word count or number of lines), Product Field (a single line of product data: SKU, categories or tags, with a label, inline/badge/list terms and a copy-to-clipboard SKU), Product Meta (stacks Product Field rows into one list with a shared label column, row gap and divider), Related Products (a grid or list of related products with per-device columns and gaps, card styling, image ratio and hover, and toggles for image, title, price, rating and add-to-cart) and Product Stock (stock status as text or a badge, with your own wording for in stock / out of stock / on backorder, an optional icon, the remaining quantity and a low-stock threshold with its own colors).
* Social Share: added a Product Share variation that shares the current WooCommerce product, carrying its title and featured image with the link.

= 1.0.10 =
* Banner: the "Any blocks" content option now works again. The inner-blocks area added in 1.0.7 was missing from the released source, so a banner set to "Any blocks" rendered the built-in placeholder text instead of the blocks inside it. Existing banners are unaffected and need no changes.
* Tabs: restored the Tab child block introduced in 1.0.7, which the released source was also missing.

= 1.0.9 =
* Added an optional, admin-only deactivation feedback survey so we can learn why the plugin is being removed. It runs only on the Plugins screen, never blocks deactivation, and can be disabled with a filter. See the "External services" section for exactly what is sent.

= 1.0.8 =
* WordPress 7.1 compatibility: inspector controls (Text, Select, Range and Search) now use the new 40px default control size, matching WordPress 7.1 and clearing the related deprecation notice. Tested up to 7.1.

= 1.0.7 =
* Tabs: each tab can now hold any blocks, not just text. A new Tab child block keeps the tab's label, icon and an optional line of default text, with its own inner-blocks area below for images, buttons, columns and more. Existing Tabs are migrated automatically the first time they're opened.
* Post Grid: added a card style option — Stacked (image over text, the default) or Overlay (image as the background with the text on top) — plus a "Feature first post" toggle that makes the first post span the full row with its image beside the text.
* Post Grid: added an optional reading time in the meta line, estimated from each post's own length (with a configurable reading speed / words-per-minute).
* Banner: added an optional inner-blocks area above the heading, so a breadcrumb, an eyebrow or a meta line can sit inside the hero.
* Banner: added a Content choice — Fields, the built-in heading, description and buttons (how every banner has always worked, and still the default), or Any blocks, which hides those fields and lets you build the banner from blocks instead: columns, images, a form, anything. The heading, description and button text are kept, not cleared, so switching back to Fields restores them unchanged. Existing banners are untouched.
* Table of Contents: added a "Highlight active section" (scroll-spy) option that marks the link of the section currently in view, with its own active-link colour.
* Pricing Table: each feature can now be marked included or not included (a ✓ or a muted ✕ per line), edited with a per-feature toggle. Older plans that stored features as plain lines keep working.
* Added six new brand icons to the Social Icons and Social Share blocks — Messenger, Zalo, WhatsApp, Telegram, TikTok and YouTube — in both official-colour and monochrome (tinted) modes. WhatsApp and Telegram are also available as share buttons in the Social Share block.
* Added a shared image hover effect (zoom, zoom-out, slide, blur, grayscale, sepia and more) to the media blocks — Image and Images Gallery now share the same hover controls, and the Timeline media follows suit.
* Collection blocks (Gallery, Grid, Slides and more): border and shadow are now split between the wrapper and each item, so you can style the container and its items independently. Existing content is migrated automatically.
* Notice: the icon can now be aligned along the cross axis (top / center / bottom).
* Table of Contents: numbered markers now reflect the heading hierarchy (e.g. 3.1, 3.2) using CSS counters.
* Added inserter previews for the Post Filter child blocks (Search, Taxonomy and Reset).
* Fixed the Lottie block so its animation SVG is kept out of React's conditional render, preventing the animation from disappearing.

= 1.0.6 =
* WordPress.org review fixes: documented the external services the plugin can connect to (Facebook Graph, Instagram and Google Maps) with their Terms/Privacy links, and added build-tool instructions alongside the public source-code link.
* Feed blocks: the editor-only demo media for the Facebook Feed and Instagram Feed blocks now uses self-contained inline placeholders instead of loading sample images from a remote host.
* Subscribe Form: uploaded file attachments are now staged through WordPress's own `wp_handle_upload()` instead of `move_uploaded_file()`.

= 1.0.5 =
* Banner: added a Content Box Width control that caps the width of the content box while keeping the background full-bleed, so a full-width banner can align its content with the site grid.
* Reworded the plugin name, description and tags around the WordPress block editor, and added a demo link to the readme.
* Plugin-check / WordPress.org review cleanups: output-escaping and input-sanitization tidy-ups in the Post Filter fields and the Filter: Reset, Search and Taxonomy blocks.

= 1.0.4 =
* Added five WooCommerce single-product blocks (grouped under a new WooCommerce category, shown only when WooCommerce is active): Product Name, Product Price (regular/sale price + configurable strike-through), Product Rating (stars / number / count with per-part styling), Product Image (thumbnail carousel with arrows, positions, autoplay and a fixed image height) and Product Details (Description / Additional information / Reviews tabs with a sliding indicator, real WooCommerce reviews, numbered/load-more pagination and per-tab styling).
* Added a Post Filter block with Search, Taxonomy and Reset children: a filter bar that drives a chosen Post Grid — search as you type, narrow by one or more taxonomies (dropdown or checkbox list) and clear everything with a reset link that appears only once there is something to clear. Each field has its own background, border, shadow and focus colour.
* Added a Notice block (info / success / warning / danger / neutral callout with an icon, title, message and an optional dismiss that can be remembered).
* Added a Data Table block (own columns and rows, styled header, striped rows, hover and first-column highlights, per-column alignment, cell borders, padding and typography, horizontal scroll past a max width).
* Added a Taxonomy block (terms of any taxonomy as a list, inline row, dropdown or grid, with counts, hierarchy, prefix/suffix, separator and styled term chips).
* Added an RSS Feed block (entries from any RSS/Atom URL as a list or grid, with item count, cache time, sort order, thumbnail, date, author, source, excerpt and a read-more link).
* Added Facebook Feed and Instagram Feed blocks — posts and media fetched server-side and cached (tokens never reach the browser), in grid, list, masonry, carousel, hover-overlay or card layouts.
* Post Grid: a styleable result count, aligned read-more buttons, a blockId that survives a reload, one typography panel per element, pagination that previews the active state on hover, and an empty state that no longer repeats itself.
* Block CSS is now generated for the current block-theme template (e.g. the WooCommerce single-product template), so blocks placed directly in a site-editor template render their styles on the front end.
* Front-end inline editing extended to five more blocks — Star Rating, Modal, Notice, Icon List and Data Table — bringing the total to 35 editable blocks.

= 1.0.3 =
* Added five new blocks: Pricing Table, Team Member, Post Grid, Progress Bar and Timeline.
* Front-end inline editor: logged-in users with edit permission can click text on the live page and edit it in place — changes save per block (markup and generated CSS preserved) and are recorded as post notes.
* Editable blocks (30): Heading, Text, Button, Table of Contents, Progress Bar, Before / After, Banner, CTA, Info Box, Testimonial, Team Member, Countdown, the Subscribe Form fields (Name, Email, Phone, Message, Website, Date, Select, Radio, Checkbox, Toggle, Upload), FAQ, Tabs, Steps, Timeline, Pricing Table, Counter and Comparison Table.
* New Editing settings tab: toggle the inline editor, choose which roles may edit (administrators always allowed, Editor on by default) and which blocks are editable.
* Admin dashboard redesign: a left sidebar with General / Blocks / Editing sections; blocks shown as a searchable, group-filtered card grid with previews and enable/disable-all controls.

= 1.0.2 =
* Added many new blocks: Counter, Info Box, Slides (with Slide), Social Share, Table of Contents, Before / After, Breadcrumb, Steps, Tabs, Video Popup, Comparison Table, Google Map, Images Gallery, Banner, CTA and an AJAX Subscribe Form with field child blocks.
* Container: added position and offset controls; Table of Contents supports a scrollable list.
* Video Popup: added an inline play mode and MP4 upload; Comparison Table gained dedicated badge styling.
* Grid layout refinements and a refreshed admin dashboard.

= 1.0.1 =
* Added ten new blocks: Button, Heading, Image, Countdown, FAQ (with optional FAQPage schema), Social Icons, Grid, Testimonial, Separator and Text.
* Added JavaScript translations and skeleton inserter previews for all blocks.
* Security: hardened CSS value sanitization — colour, gradient, enum, position and numeric attributes are validated against allow-lists at generation time before being printed inline.
* Fixed the admin menu position and the text-domain load hook.

= 1.0.0 =
* Initial release with the Container block.

== Upgrade Notice ==

= 2.0.3 =
Marks the plugin as tested with WordPress 7.2. Nothing about how your site behaves changes.

= 2.0.2 =
New plugin name and description only. Nothing about how your site behaves changes.

= 2.0.0 =
Adds an optional MCP module that lets an AI client you connect read your design, draft pages and edit page text. Changes to a published page wait on a copy until you apply them. It is off by default and needs WordPress 7.0 plus the MCP Adapter plugin; with it off, nothing about this release changes how your site behaves.

= 1.0.16 =
Adds a one-time, dismissible suggestion for Flexa FormFlow, our free form builder. Nothing else changes.

= 1.0.15 =
Gives each "Read more" button an accessible name that includes the post title. No visual or content changes.

= 1.0.13 =
Fixes the deactivation survey stacking multiple "Before you go" dialogs when several Flexa plugins are active.

= 1.0.12 =
Security hardening for background-image CSS output. Recommended for all users; no changes to how your content looks.

= 1.0.11 =
Adds seven more WooCommerce single-product blocks (Add to Cart, Product Description, Product Excerpt, Product Field, Product Meta, Related Products and Product Stock) and a Product Share variation of the Social Share block.

= 1.0.10 =
Fixes banners set to "Any blocks" rendering placeholder text instead of their inner blocks, and restores the Tab child block.

= 1.0.9 =
Adds an optional, admin-only deactivation feedback survey. It never blocks deactivation and can be turned off with a filter.
