=== Kayzart — AI Landing Page Builder with Real HTML ===
Contributors: ksartoffice
Tags: landing page, ai editor, custom html, tailwind, live preview
Requires at least: 5.9
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 3.5.4
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Build landing pages with AI inside WordPress — bring your own AI key. Real HTML/CSS you can edit live. No drag-and-drop, no builder lock-in.

== Description ==
Kayzart turns a plain-language brief into real, editable HTML and CSS inside WordPress. Its live editor gives you direct access to HTML, CSS, and JavaScript, renders every change as you work, and publishes the result as a clean page independent from your active theme. It is not a drag-and-drop page builder — no blocks, and no builder markup left behind in your database. What you get is code you own, with AI built into the workflow.

**New in 3.0: AI builds the page, you keep the code**
Start from Kayzart > Add new: give the page a title, describe the page you want in plain language, and choose Generate with AI. Page type and CSS mode sit right below in Page settings, and Start with a blank page remains available whenever you want to write or paste the code yourself.

From there, keep going by prompt or by hand. Describe a change and the AI edits your page's HTML and CSS directly — no copy-pasting between a chatbot and your editor. Select an element in the preview and tell the AI what to change about just that part. Each request runs as a background job with a running activity log you can watch or cancel, and the result is applied to your editor tabs for you to review before you save.

The AI is told which fonts your site can actually render — the families registered by your theme and the WordPress Font Library, plus system font stacks — so the type it picks renders on your visitors' devices instead of silently falling back to the browser default.

For safety, the AI edits markup and styles only — your JavaScript is read-only context it can read but never change, so AI editing can't inject or rewrite scripts on your page.

On WordPress 7.0 and later, Kayzart uses the WordPress AI Client and your configured Connector. On WordPress 5.9 through 6.9, it connects directly to OpenAI with the API key you configure in Kayzart and uses gpt-6.2-sol. WordPress 7.0 sites configure the provider in Connectors rather than in Kayzart; a direct key saved before the upgrade keeps working and stays manageable until you remove it. There is no per-edit fee to Kayzart; requests use the site's AI connection. AI editing is available by default to administrators and editors.

**Or bring the code yourself**
Write the page by hand, start from a template, drop in code from a designer, or paste what an AI tool gave you — then ask the built-in AI to refine it. The source doesn't matter — Kayzart is where that code becomes a page you can preview, keep editing, and ship in minutes, without a child theme and without fighting your theme's header, footer, and styles.

**Who this is for**
Freelancers, agencies, and developers who need a clean landing page fast and want full control over the result — without a child theme, a drag-and-drop builder, or a build pipeline. If you don't write code, you can still get a page: describe it and let the AI build it, ask for changes in plain language, and edit text, links, and images visually from the Elements panel. The difference is that when you do want the code, it is right there and it is yours.

**What you can do**
* Start with a bundled business service template in Japanese or English, each with its own Google Fonts typography and motion configured through HTML attributes, without an AI connection or template server
* Describe a page from Kayzart > Add new and have the AI build it as the editor opens
* Edit your page with AI in plain language — it changes the actual HTML and CSS, inside WordPress
* Keep JavaScript AI-safe: the AI reads your JS for context but never edits it
* Point the AI at a selected preview element to refine just that part
* Let the AI style with fonts your site actually has — your theme's and Font Library families, plus system stacks
* Watch each AI edit run as a background job with a live activity log, and cancel any time
* Review AI changes in the editor before you save — nothing is published automatically
* Edit everything live with a CodeMirror 6 editor and instant iframe preview
* Click an element in the preview to jump to its code (real-time DOM selection)
* Keep the page theme-independent in Standalone mode, or render inside your theme in Theme mode
* Use plain CSS or TailwindCSS (auto-compiled) per page, and switch a page between the two later
* Run modern JavaScript (Classic script or ES Module)
* Bring a full HTML/CSS/JS page from anywhere and run it as-is
* Open Kayzart straight from the block or classic editor, which shows a Kayzart card instead of the usual content area
* Duplicate an existing landing page as a draft from the page list
* Write site-wide AI instructions once — text and background colors, fonts, tone of voice — and every AI request follows them
* Tune AI editing site-wide: default model, maximum turns per request, and maximum instruction length

**Works great with**
Bring HTML from anywhere — hand-written, a template, a designer, or an AI tool like ChatGPT, Claude, Gemini, or v0 — then keep editing it with the AI built into Kayzart. Whether the code starts as a paste from a chatbot or a hand-written draft, Kayzart is where it becomes a real, publishable WordPress page you can refine by hand or by prompt.

Development repository: https://github.com/ksartoffice/kayzart-live-code-editor

The admin editor bundle (assets/dist/) is compiled from the TypeScript/React sources in src/ with Vite. Building requires Node.js 20.19 or later. To reproduce the build from the repository: install dependencies with `npm install` and `composer install`, then run `npm run build` to generate the bundled assets. `npm run plugin-zip` produces the distributable package.

== Installation ==
1. Install and activate Kayzart from Plugins.
2. To use AI on WordPress 7.0+, configure a provider in Connectors. On WordPress 5.9–6.9, add your OpenAI API key in Kayzart > Settings. The same settings screen shows whether AI editing is ready. AI editing is available by default to administrators and editors.
3. Go to Kayzart > Add new and choose From a template, Create with AI, or Start blank. Templates work without configuring AI.
4. For a template, preview it, enter an optional title, and choose Create from this template. For AI, describe your page and choose Generate a page with AI; review the generated draft in the editor. For your own code, choose Start blank. Page type and CSS mode remain available for AI and blank pages.
5. Keep refining by prompt or by hand — or paste your own HTML/CSS/JS from any source — while the live preview renders as you edit.
6. Publish or update. Use Standalone mode for a clean, theme-free landing page.
7. For an existing page, open Pages and choose Edit with Kayzart, or open the page in the block or classic editor and use the Kayzart card.
8. Optional: Kayzart > Settings to enable Kayzart for posts or custom post types, and to set the default AI model, site-wide AI instructions, maximum AI turns, and maximum instruction length.

== Frequently Asked Questions ==
= How do the bundled free templates work? =
Choose From a template in Kayzart > Add new and select Japanese or English under Page language. The thumbnail, desktop/mobile preview, and new draft use the selected language. Japanese sites start with Japanese; other sites start with English, independently of the administrator's language. The template uses TailwindCSS and Standalone mode. Select text or images in the preview and use Elements to replace them, or edit the HTML and CSS directly. Replace sample descriptions, links, and contact details before publishing. Both language versions, thumbnails, and the placeholder image are bundled with the plugin; using them does not contact a template service or start an AI request. Changing the selection affects new pages only.

= Are the photos in the template thumbnail included in my page? =
No. The thumbnail shows an example with a photograph. The detailed preview and your draft use a placeholder instead. On creation, Kayzart copies that placeholder into your WordPress media library for that page; replace it with your own photo and alternative text. Independently created template pages have separate placeholder attachments. Editing a created page does not change the original template, and a later template update does not overwrite your page. Creating a template page requires permission to create Pages and upload media, with Pages enabled in Kayzart settings.

= What is Kayzart and what can I build with it? =
Kayzart is an AI-assisted, live HTML/CSS/JavaScript editor for WordPress. You build clean, theme-independent landing pages: describe the page and let the AI write it, or write and paste your own HTML, CSS, and JavaScript — then watch the live preview render as you edit, and publish. No drag-and-drop builder, no child theme, no build pipeline. Use Standalone mode to keep the page free of your theme's header, footer, and styles, or Theme mode to render inside your theme.

= How do I create a page with AI from scratch? =
Go to Kayzart > Add new, enter an optional title, and describe the page you want in plain language — for example, a landing page for a new service with a hero section, features, pricing, and a contact form. Choose Generate with AI: the page is created, the editor opens with code hidden and the AI panel visible, and the AI begins building immediately. You review the result and nothing is published until you save.

= How does Kayzart remember the editor layout? =
When you open an existing Kayzart page, Kayzart restores your last code visibility, tools-panel state, selected tab, and panel width for that site, WordPress user, browser, and screen size. An AI-created page opens with code hidden and the AI panel visible; a template page opens with code hidden and Elements visible; a blank page opens with code visible and the tools panel closed. Those entry-specific starting states do not overwrite your saved preference. Compact screens keep a separate layout and start with the tools panel closed until you choose otherwise.

= I already have HTML/CSS/JS (hand-written, a template, or from an AI tool). How do I use it in WordPress? =
Create a landing page, then paste the HTML, CSS, and JavaScript into their tabs. You can also convert an existing WordPress page from the page list or edit screen; Kayzart keeps the existing post content as the initial HTML. If you have one complete HTML document, use the full HTML import feature to split it into the right fields. The live preview renders it immediately, and you can keep editing before you publish.

= Can AI edit the page for me, right inside WordPress? =
Yes. In the editor's AI tab, describe the change you want and the AI edits your page's HTML and CSS directly — you don't copy code back and forth from a chatbot. You can also select an element in the preview and ask the AI to change just that part. Each request runs as a background job you can watch or cancel, and the result is applied to your editor tabs for you to review. Nothing is published until you save. For safety, the AI edits markup and styles only and treats your JavaScript as read-only context, so it can't add or rewrite scripts. AI editing works on every supported WordPress version after an AI connection is configured.

= How do I set up AI editing? What does it cost? =
On WordPress 7.0 and later, configure a provider such as OpenAI, Anthropic, or Google through WordPress Connectors. On WordPress 5.9–6.9, enter an OpenAI API key in Kayzart > Settings; it is stored as a non-autoloaded WordPress option unless you provide KAYZART_OPENAI_API_KEY as an environment variable or PHP constant. WordPress 7.0 does not offer the direct key field, because Connectors holds one provider for every plugin on the site. A key saved before the upgrade keeps running your edits until a Connector is ready, and can be replaced or removed in Kayzart > Settings; once removed it cannot be entered again. There is no Kayzart account or per-edit Kayzart fee; you pay your selected provider for usage.

= Who can use AI editing, and can I turn it off? =
Access is controlled by a dedicated capability. Administrators and editors receive it on activation. Sites using standard WordPress capability-management tools can grant or remove it for other roles or individual users. Users without permission don't see the AI features at all. Site owners can also disable the feature entirely with a filter.

= Which AI model does it use? =
Connector-based editing follows the models exposed by the configured WordPress provider and can use Auto or a selected model. Direct OpenAI editing uses gpt-6.2-sol; developers can switch it with the `kayzart_ai_openai_model` filter. A replacement model must support Responses API function calling and strict JSON-schema output.

= Which fonts will the AI use? =
Only fonts your site can really render. Kayzart passes the AI the font families registered on your site — those defined by your theme (theme.json) and any added through the WordPress Font Library — along with three system font stacks that need no download. That is why AI-styled pages keep their typography for visitors instead of falling back to the browser default. The AI cannot load remote fonts or external stylesheets. If you want a specific typeface, add it to the Font Library first and it becomes available to the AI.

= Can I control how much the AI does per request? =
Yes. Kayzart > Settings has a maximum number of AI turns per request — the AI works in steps, and this caps how many steps one request may take — and a maximum instruction length in characters. The same screen reports the selected AI backend, connection state, Action Scheduler, and required PHP extensions.

= Do I have to repeat my colors and style rules in every AI instruction? =
No. Write them once in Site-wide AI instructions under Kayzart > Settings — for example your text and background colors, preferred fonts, or tone of voice — and they are added to every AI request on the site, for new pages and edits alike. When an individual instruction says otherwise, that instruction wins, and on an existing page the AI applies them to what it creates or changes rather than restyling the rest of the page. They never override Kayzart's security rules.

= What happens when I open a Kayzart page in the block or classic editor? =
Instead of the usual content area you get a Kayzart card, so the page's HTML is never edited in two places at once. You can still change the page title and all the normal WordPress page settings there, view the page, or jump straight into the Kayzart editor from the card.

= Do I need to know how to code? =
No, not to get a page. Describe what you want from Kayzart > Add new and the AI writes the HTML and CSS for you, then keep asking for changes in plain language or edit text, links, and images visually from the Elements panel. Basic familiarity with HTML/CSS helps when fine-tuning, and Kayzart gives you that full control the moment you want it — the code is right there, and it is yours.

= Can I use shortcodes? =
Yes. You can place WordPress shortcodes directly in the HTML editor. They are not expanded inside the live preview iframe, but they are processed normally on the published page or front-end view.

= Can I duplicate an existing landing page? =
Yes. From the Pages list, choose Duplicate with Kayzart for a Kayzart-managed page. Kayzart creates a new draft copy with the page content, Kayzart settings, featured image, and taxonomy terms carried over.

= Can I use TailwindCSS? =
Yes, and it is the recommended mode — the AI reads and edits utility classes more reliably than long custom stylesheets. Choose TailwindCSS when you create a page or when you first open an existing page with Kayzart, and Kayzart compiles the utility classes for you. You can also switch a page between Normal HTML/CSS and TailwindCSS later from the editor settings panel. It uses TailwindCSS v4, so the latest utility syntax works out of the box.

= What is Standalone mode? =
Standalone mode renders your landing page without the active theme's layout — the theme's header, footer, content template, styles, and scripts are not loaded, so your page isn't affected by theme CSS or JavaScript. Kayzart's own styles and scripts (and your page's CSS/JS) are still loaded, so the editor runtime and your page behave as expected. Use it when you want a clean, theme-independent landing page.

= What is Theme mode? =
Theme mode renders your Kayzart content inside the active theme's template, so the page keeps your theme's header, footer, and styling.

= Where is the code stored? =
HTML is stored in the post content; CSS, JavaScript, Tailwind/template modes, and other Kayzart settings are stored in post meta.

= Does Kayzart send usage data to its own servers? =
No usage data is sent automatically. Kayzart includes an optional administrator survey under Kayzart > Settings > Feedback, and an optional one-question survey when you individually deactivate it from the regular Plugins screen. Answers are sent only when you explicitly choose to send them. Both can be skipped and neither includes the site URL, administrator email address, API key, page content, usage history, or a persistent installation identifier. AI editing uses the AI connection configured by the site.

== Screenshots ==
1. Describe the page you want on the create screen, then pick TailwindCSS or Normal HTML/CSS mode.
2. An AI-created page opens with the code hidden — just the live page and the AI panel beside it.
3. Edit the result in the split editor with HTML, CSS, JavaScript, and live preview panes.
4. Ask the AI for a change in plain language from the AI tab, right inside WordPress.
5. Select an element in the preview and have the AI refine just that part.
6. Select preview text and refine the matching element from the Elements panel.
7. Import a complete HTML document from any source and review the detected sections before importing.
8. Open Kayzart from the block editor, which shows a Kayzart card in place of the content area.
9. Set the default AI model, turn and instruction limits, and check the AI requirements in Settings.

== Changelog ==
= 3.5.4 =
* Change: Direct OpenAI editing (WordPress 5.9–6.9) now uses gpt-6.2-sol, the newer OpenAI Sol model, at the same price as gpt-6-sol.
* Improve: Tested with WordPress 7.2.
* Fix: Add new keeps the same width on every tab, so choosing From a template no longer shifts the page sideways.

= 3.5.3 =
* Improve: Update TailwindPHP to v1.8.4.1.

= 3.5.2 =
* Fix: AI editing now explains when the provider has no credits remaining or has reached a billing or usage limit, with guidance to check the provider settings. These failures stop immediately instead of retrying; temporary rate limits still retry.

= 3.5.1 =
* Improve: Browse bundled templates in a compact card grid. Open details and preview to enter a page title and create a draft, keeping your input when switching templates or languages.

= 3.5.0 =
* Add: Start a page from a bundled template in Kayzart > Add new — a Japanese and an English business landing page, each with its own design and Google Fonts typography (Noto Sans JP; Instrument Sans and Instrument Serif). Templates are built with Tailwind CSS utilities, create a draft without an AI connection, and include a library-free motion module you adjust through HTML attributes while AI keeps JavaScript read-only. Each template card explains external font loading before preview or creation.
* Improve: Choose between a template, AI generation, and a blank page in Add new, keeping an unfinished AI instruction when switching to templates.

= 3.4.4 =
* Fix: Keep the bundled AI job scheduler compatible with WordPress 5.9 and later, including admin screens and multiple queued jobs. Newer WordPress versions continue using Action Scheduler 4.0.
* Fix: Cancel all duplicate worker and deadline actions for a canceled AI job while preserving other jobs' scheduled actions.

= 3.4.3 =
* Fix: Resolve Plugin Check warnings by unslashing and sanitizing the request method in the optional deactivation survey.

= 3.4.2 =
* Add: An optional one-question survey before individual deactivation on the Plugins screen. Send a reason or comment, skip it, or cancel. Nothing is sent without an explicit submission, and delivery failure never prevents deactivation.

= 3.4.1 =
* Fix: AI editing no longer fails with "Cookie check failed" after you log in again or keep the editor open for a long time. Kayzart now renews the security token and retries, as saving already did.
* Fix: After a temporary server error, the preview no longer keeps showing the error page when you save or reload it. The next reload fetches the preview again.
* Fix: The settings sidebar no longer disappears when another plugin's PHP warnings appear in the AI edit history response.

= 3.4.0 =
* Add: Enter a page description or editing instruction before connecting AI, open connection settings in a separate tab, and check availability again without losing your input or unsaved code. Generation starts only when you choose to generate or send.
* Improve: Add step-by-step AI connection guides, a save button next to the API key field, and collapsible advanced AI settings. Use WordPress Connectors when available, with direct OpenAI setup for older or unsupported environments.

= 3.3.0 =
* Add: Include a URL in an AI instruction, such as "use this site as a reference" or "add this article to the page", and Kayzart reads that page first, so the AI works from what the page actually says. Up to three pages per instruction; administrators can turn this off with the new Linked pages setting in Kayzart > Settings.
* Improve: Optimize AI page creation.

= 3.2.0 =
* Change: Direct OpenAI editing (WordPress 5.9–6.9) now uses gpt-6-sol for higher-quality pages. It costs more per edit than gpt-5.6-luna.
* Add: The `kayzart_ai_openai_model` filter lets developers choose the model used for direct OpenAI editing.
* Fix: On WordPress 5.9–6.9, the Default AI model setting shows the OpenAI model before an API key is entered, instead of pointing to Connectors, which these versions do not have.

= 3.1.1 =
* Add: After you have saved Kayzart pages a few times over at least a week, administrators see a one-time invitation to review Kayzart on WordPress.org. It can be postponed once or turned off, and nothing is sent from your site.
* Add: Support and review links on the Plugins screen and in the footer of Kayzart's own screens.

= 3.1.0 =
* Add: Site-wide AI instructions in Kayzart > Settings — write your text and background colors, fonts, or tone of voice once, and every AI request, for new pages and edits alike, follows them. An individual instruction still takes precedence.

= 3.0.3 =
* Improve: Update the Tailwind compiler to TailwindCSS 4.3.3 support.
* Note: The default sans-serif font stack now matches TailwindCSS 4.3.

= 3.0.2 =
* Improve: Update CodeMirror, Emmet, and HTML parsing dependencies for improved editor stability.
* Maintenance: Remove unused frontend dependencies.

= 3.0.1 =
* Improve: Add a button inside the code panel to collapse it directly.

= 3.0.0 =
* Add: AI editing inside WordPress — describe a change in plain language and the AI edits your page's HTML and CSS directly.
* Add: Create a page from a prompt. Describe the page on Kayzart > Add new and the AI starts building it as soon as the editor opens.
* Add: Point the AI at a selected preview element to refine just that part.
* Add: Offer the AI the fonts your site can actually render — theme.json and Font Library families plus system font stacks — so AI-chosen typography no longer falls back to the browser default.
* Security: AI editing treats JavaScript as read-only context and never modifies it, so it can't inject or rewrite scripts.
* Add: Run AI edits as background jobs with a live activity log, cancel support, and a per-page edit history; results are applied for review and never published without saving.
* Add: Use WordPress AI Client/Connectors on WordPress 7.0+, or connect directly to OpenAI on WordPress 5.9–6.9.
* Security: Protect AI editing with a dedicated capability, available by default to administrators and editors.
* Infrastructure: Support WordPress 5.9+ and run AI editing with an Action Scheduler job runtime.
* Add: Settings for AI editing — default model, maximum AI turns per request, and maximum instruction length — alongside a requirements checklist that reports whether AI editing can run on your site.
* Add: A Kayzart menu in the admin sidebar that opens the create screen directly.
* Add: Switch a page between Normal HTML/CSS and TailwindCSS after it was created, from the editor settings panel.
* Improve: Compile TailwindCSS reliably on large HTML documents.
* Change: Show a Kayzart card in the block and classic editors for Kayzart-managed pages, with the page title, a view link, and a way into the Kayzart editor.
* Change: Rename the plugin to Kayzart — AI Landing Page Builder with Real HTML.
* Change: Make Add new AI-first with Generate with AI and Start with a blank page actions, with page type and CSS mode grouped under Page settings.
* Change: Open AI-created pages with code hidden and the AI panel visible, and blank pages with code visible and the tools panel closed. Normal visits restore each user's last desktop or compact layout.
* Change: Remove the site-wide Default editor layout setting while retaining its saved value as an upgrade fallback.
* Improve: Add accessible panel and tab semantics, keyboard tab navigation, compact Escape handling, focus restoration, and keyboard panel resizing.
* Change: Creating a page no longer happens the instant you click a menu item. Choose the title, AI instruction, and the page settings first, then create — so the editor opens ready to use and stray drafts are not left behind.
* Change: Move Kayzart settings from Settings to the Kayzart menu.
* Change: Rename the page list actions to Edit with Kayzart, Add with Kayzart, Duplicate with Kayzart, and Start editing with Kayzart, and show them ahead of the default row actions. Opening an existing page with Kayzart shows a confirmation screen that states the page content is kept.
* Change: Mark Kayzart-managed pages in the page list with a Kayzart label.

= 2.3.0 =
* Add: Keep full-page revision history for HTML, CSS, JavaScript, and page settings.
* Add: Load complete saved versions from the editor settings.

= 2.2.3 =
* Add: Duplicate an existing landing page as a draft from the page list.

= 2.2.2 =
* Add: Show placeholders for shortcodes in the live preview.

= 2.2.1 =
* Add: Edit preview images from the Elements panel.
* Fix: Keep nested text edits stable.

= 2.2.0 =
* Add: Show link and button editing in the Elements panel.
* Add: Let admins hide code panels by default.
* Improve: Make Elements text editing easier for non-coders.

= 2.1.1 =
* Fix: Apply element inner HTML edits to the live preview safely.

= 2.1.0 =
* Add: Convert existing posts into landing pages.
* Add: Format HTML, CSS, and JavaScript from the editor.
* Add: Replace preview images from the media library.
* Improve: Reduce preview flicker and preserve scroll position.

= 2.0.7 =
* Fix: Resolve front page preview returning a 404.

= 2.0.6 =
* Add: Export full HTML from the editor.
* Improve: Refine element attribute field layout.

= 2.0.5 =
* Add: Select parent elements from the preview tools.
* Fix: Bug fixes and stability improvements.

= 2.0.4 =
* Update: Rename visible brand text to Kayzart.

= 2.0.3 =
* Add: Show unsaved changes in the editor gutter.

= 2.0.2 =
* Fix: Bug fixes and stability improvements.

= 2.0.1 =
* Fix: Bug fixes and stability improvements.

= 2.0.0 =
* Refresh: Rebuilt the landing page editor for a simpler workflow.
* Improve: Streamlined page creation, editing, preview, and settings.
* Update: Cleaned up legacy features and internal structure.

= 1.3.6 =
* Update: Minor changes.

= 1.3.5 =
* Docs: Add screenshots section.

= 1.3.4 =
* Update: Dependency maintenance.

= 1.3.3 =
* Improve: Add resizable settings panel with width persistence.
* Add: Introduce preview override action events.

= 1.3.2 =
* Security: Security update and hardening improvements.

= 1.3.1 =
* Fix: Bug fixes and stability improvements.

= 1.3.0 =
* Introduce CodeMirror 6 editor runtime and remove legacy bundled loader assets.

= 1.2.1 =
* Fix: Minor internal code cleanup

= 1.2.0 =
* Add JavaScript execution mode selector (Classic script / Module) in the JavaScript tab.
* Add ES Module runtime contract support with context injection (`root`, `document`, `host`, `onCleanup`).

= 1.1.3 =
* Fix: Bug fixes and stability improvements.

= 1.1.2 =
* Security: Security update and hardening improvements.

= 1.1.1 =
* Security: Implemented security-related improvements and hardening updates.

= 1.1.0 =
* Add external embed allowlist settings.
* Other: Internal improvements and maintenance updates.

= 1.0.1 =
* Initial release.

== External services ==
**Google Fonts (bundled Business Motion templates)**

The Business Motion templates use fonts from Google Fonts. The Japanese template uses Noto Sans JP (weights 400, 500, 700, and 900); the English template uses Instrument Sans (weights 400, 500, 600, and 700) and Instrument Serif (italic). Only these families can be declared by a bundled template. Each card identifies its fonts and explains the external connection before the Preview template and Create from this template buttons. There is no separate opt-in checkbox, confirmation dialog, account, or site-wide font setting. Opening the template list, installing, activating, or updating Kayzart does not contact Google Fonts or preconnect to Google.

After you choose to preview a template, your browser requests a stylesheet from https://fonts.googleapis.com/ and font files from https://fonts.gstatic.com/. Pages you create from these templates make the same browser requests when displayed, including in the editor preview and on the published site. These requests expose normal connection information, such as the visitor's IP address and browser HTTP headers, to Google. The stylesheet link uses a no-referrer policy. Kayzart does not add tracking parameters, send the page text through the Google Fonts text parameter, or contact Google from the WordPress server for this feature. JavaScript for the template is bundled locally; no JavaScript library or analytics service is loaded. If fonts cannot load, the page uses system fallback fonts and remains usable. To remove Google Fonts from a created page, remove its Google Fonts stylesheet link from the custom head; the font stack will fall back to local fonts.

Google Fonts: https://fonts.google.com/ — API documentation and terms: https://developers.google.com/fonts/docs/css2 and https://developers.google.com/terms — privacy policy: https://policies.google.com/privacy

Kayzart sends AI requests only after a site administrator configures an AI connection and a permitted user requests an AI operation. Requests can include the user's instruction, page title, HTML, custom head markup, CSS, read-only JavaScript context, selected element context, available font names, and recent Kayzart AI edit context.

On WordPress 5.9–6.9, and as a fallback on newer versions, requests are sent directly to the OpenAI Responses API using the site's API key and gpt-6.2-sol (or the model set with the `kayzart_ai_openai_model` filter). OpenAI terms: https://openai.com/policies/terms-of-use/ — privacy policy: https://openai.com/policies/privacy-policy/

On WordPress 7.0+, a configured WordPress Connector is preferred. Data handling and terms are determined by the provider selected in WordPress Connectors.

When an AI instruction contains URLs, Kayzart fetches the first three of those pages from the site's server before calling the AI provider, so the AI can use what they actually say. Only URLs the user typed into that instruction are requested, each once; no links on the fetched pages are followed, and addresses on private or local networks are refused. The text, title, description and image addresses extracted from each page are sent to the AI provider as part of the request. Administrators can turn this off with the "Linked pages" setting under Kayzart > Settings > AI editing.

Kayzart also offers administrators an optional product feedback survey. Every question in it is optional. No request is made merely by installing, activating, updating, or viewing the plugin or survey. When an administrator explicitly submits the form, the selected answers, optional free-text comments, survey version, plugin version, WordPress version, and administrator interface locale are sent to https://feedback.kayzart.com/ and retained for two years. An administrator can review what they sent and send a correction, which replaces the earlier answer. The survey does not send the site URL, administrator name or email address, page content, installed plugin list, or a persistent installation identifier. The receiving server may process IP addresses in short-lived security and abuse-prevention logs. The survey stops being offered after 31 August 2027, or earlier if the service reports that it has closed.

Kayzart privacy policy: https://kayzart.com/en/privacy/ — terms: https://kayzart.com/en/terms-of-use/

The independent deactivation survey sends a selected reason and/or optional comment (up to 1,000 characters), a random answer UUID, survey version, Kayzart and WordPress versions, and admin language to https://feedback.kayzart.com/v1/deactivation-responses only when you choose Send answer and deactivate. Answers are retained for two years. It does not send API keys, site URLs, email addresses, page content, usage history, or persistent installation identifiers. Please do not include private information in comments. The receiving server may retain IP addresses in security logs. Showing, cancelling, or skipping the survey sends nothing. It is not shown for bulk, CLI, or network-admin deactivations. Delivery failure does not prevent deactivation. This survey is separate from the product survey campaign and its end date.

== Credits ==
This plugin bundles third-party libraries:
* CodeMirror - MIT License - https://github.com/codemirror
* Emmet CodeMirror 6 Plugin - MIT License - https://github.com/emmetio/codemirror6-plugin
* js-beautify - MIT License - https://github.com/beautify-web/js-beautify
* Lucide - ISC License - https://github.com/lucide-icons/lucide
* parse5 - MIT License - https://github.com/inikulin/parse5
* TailwindPHP - MIT License - https://github.com/ksartoffice/tailwindphp
* Symfony Polyfill (ctype, iconv, mbstring) - MIT License - https://github.com/symfony/polyfill
* Action Scheduler - GPL-3.0-or-later - https://actionscheduler.org
