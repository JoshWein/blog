---
layout: post
title: "Porting a 2016 Chrome Extension to Manifest V3"
description: 'Chrome stopped running Manifest V2 extensions in 2025, and my 2016 extension bootify went with them. Here is what it took to port it to Manifest V3: the manifest, a service worker, chrome.scripting, bundling Bootstrap, and testing it with Playwright.'
---

<div id="top"></div>

Back in March 2016 I wrote a Chrome extension called [bootify](https://github.com/JoshWein/bootify). It does one silly thing: click the icon and it drops Bootstrap's CSS onto whatever page you're on, so a plain old HTML page suddenly looks like it was built in 2016 (which, at the time, was a compliment). You can also save a list of sites and it styles them automatically when they load.

It sat untouched for almost ten years, and at some point Chrome quietly stopped running it. When I [cleaned up my old side projects]({{ site.baseurl }}{% post_url 2026-11-21-multi-agent-workflows %}) in November, bootify wasn't just outdated, it didn't run at all. It was a Manifest V2 extension, and Chrome doesn't run those anymore.

The port itself was small. I had an agent do it, and not counting the bundled CSS the diff touched about a hundred lines. But there were a few things in there worth writing down, including a bug that had been in the extension since 2016. This is a short, practical walkthrough of what changed, in roughly the order you'd hit it if you were porting your own extension.

* [Why it stopped working](#why-it-stopped-working)
* [The manifest](#the-manifest)
* [Background page to service worker](#background-page-to-service-worker)
* [executeScript, and a bug from 2016](#executescript-and-a-bug-from-2016)
* [No more loading things from a CDN](#no-more-loading-things-from-a-cdn)
* [Testing it without the store](#testing-it-without-the-store)
* [What I'd do differently](#what-id-do-differently)
* [The short version](#the-short-version)
* [Sources](#sources)

## Why it stopped working

Google has been phasing out Manifest V2 for years. The Chrome Web Store stopped taking new V2 extensions back in 2022. Starting in October 2024, Chrome began disabling V2 extensions on the stable channel, and by Chrome 138 in July 2025 they were disabled for everyone with no way to turn them back on. Chrome 139 removed the last enterprise escape hatch. Then on August 31, 2026, the store removed every V2 extension that was still listed. The full timeline is on Google's [Manifest V2 support timeline](https://developer.chrome.com/docs/extensions/develop/migrate/mv2-deprecation-timeline) page.

So it wasn't a matter of bootify being a little outdated. On any current Chrome it just doesn't run, and the store listing went away with the rest of them.

[back to top](#top)
{: .back-top}

## The manifest

The manifest is where most of the changes are, and where you'll get the most errors when you first try to load the extension. Here's what I shipped in 2016 (trimmed, and with the indentation cleaned up):

{% highlight json %}
{
  "name": "bootify - A Bootstrap Injector",
  "version": "0.96",
  "manifest_version": 2,
  "permissions": ["activeTab", "storage", "tabs", "contextMenus", "*://*/*"],
  "background": { "scripts": ["background.js"], "persistent": false },
  "browser_action": { "default_title": "Add bootstrap to page." },
  "options_page": "options.html",
  "content_scripts": [{ "matches": ["<all_urls>"], "js": ["load.js"] }]
}
{% endhighlight %}

And here's the Manifest V3 version (also trimmed):

{% highlight json %}
{
  "manifest_version": 3,
  "name": "bootify - A Bootstrap Injector",
  "version": "1.0.0",
  "permissions": ["activeTab", "storage", "contextMenus", "scripting"],
  "host_permissions": ["<all_urls>"],
  "background": { "service_worker": "background.js" },
  "action": { "default_title": "Add bootstrap to page." },
  "options_page": "options.html",
  "content_scripts": [{ "matches": ["<all_urls>"], "js": ["load.js"] }],
  "web_accessible_resources": [{
    "resources": ["bootstrap.min.css"],
    "matches": ["<all_urls>"]
  }]
}
{% endhighlight %}

Going line by line:

* **`browser_action` becomes `action`.** V3 merges `browser_action` and `page_action` into one [`action`](https://developer.chrome.com/docs/extensions/develop/migrate/api-calls) key, and in code `chrome.browserAction` becomes `chrome.action`. The context menu context changes from `"browser_action"` to `"action"` too, which is an easy one to miss.
* **Host patterns move out of `permissions`.** URL patterns now go in their own `host_permissions` list. bootify still needs access to every site, since it styles saved sites on its own without a click, so `*://*/*` became `<all_urls>` there.
* **`scripting` is a new permission.** Injecting scripts now goes through the `chrome.scripting` API, and it needs this permission plus either host permissions or `activeTab`.
* **`tabs` is gone.** I asked for it in 2016 and never needed it. Funnily enough, the original `background.js` was built on a Chromium sample that had the comment "No tabs or host permissions needed!" right above the code.
* **`web_accessible_resources` is new.** It's there because of the CSS change below.

The port also fixed the 48px icon in the `icons` list, which had been pointing at the grayed out "disabled" icon for ten years.

[back to top](#top)
{: .back-top}

## Background page to service worker

In Manifest V2, an extension's background code ran in a background page. In V3 it runs in a [service worker](https://developer.chrome.com/docs/extensions/develop/migrate/to-service-workers) instead, which means a few things:

* It has no DOM and no `window`.
* It can't use `localStorage`.
* It shuts down when it's idle and starts back up when an event comes in, so your event listeners need to be registered at the top level of the script, not inside some callback that might not run again.

bootify got lucky here. I'd already set `"persistent": false` in 2016, which made it an event page, the halfway step between a background page and a service worker. All the listeners were already at the top level, so the manifest change was basically a rename from `"scripts": ["background.js"]` to `"service_worker": "background.js"`.

The one service worker problem was a leftover `getStatus` message handler that read from `localStorage`. Nothing called it anymore, so it just got deleted. (The `browserAction` and `executeScript` calls in the same file broke too, but those are API changes, covered next.) If your extension really does keep data in `localStorage` from its background page, Google's guide covers moving it to `chrome.storage`, and that part is a lot more work than what I had to do.

[back to top](#top)
{: .back-top}

## executeScript, and a bug from 2016

In V2, bootify did everything by injecting `content.js` into the tab and then running a string of code:

{% highlight js %}
chrome.browserAction.onClicked.addListener(function(tab) {
  chrome.tabs.executeScript(null, {file: "content.js"}, function() {
    chrome.tabs.executeScript(null, {code: "toggleBootstrap();"});
  });
});
{% endhighlight %}

That has two problems in V3. First, `chrome.tabs.executeScript` is gone, replaced by [`chrome.scripting.executeScript`](https://developer.chrome.com/docs/extensions/reference/api/scripting). Second, `executeScript` no longer takes a string of code. Google's [security changes](https://developer.chrome.com/docs/extensions/develop/migrate/improve-security) page says you can no longer run external logic with `executeScript()`, `eval()` or `new Function()`. Instead, you pass a real function with `func`, and any arguments with `args`.

The thing to know about `func` is that it isn't a closure. Chrome serializes the function and runs it in the tab (in the extension's isolated world, the same place `content.js` runs), so it loses anything it was bound to and only gets the `args` you pass (which have to be JSON-serializable). For bootify that was fine. It just needs to call a function by name that `content.js` already defined, so the port ended up as one small helper:

{% highlight js %}
// Runs content.js in the tab, then calls one of its functions there.
function runInTab(tabId, fnName) {
  chrome.scripting.executeScript({ target: { tabId: tabId }, files: ["content.js"] }, function () {
    if (chrome.runtime.lastError) {
      console.log(chrome.runtime.lastError.message); // e.g. chrome:// pages
      return;
    }
    chrome.scripting.executeScript({
      target: { tabId: tabId },
      func: function (name) { window[name](); },
      args: [fnName]
    });
  });
}

chrome.action.onClicked.addListener(function (tab) {
  runInTab(tab.id, "toggleBootstrap");
});
{% endhighlight %}

The functions in `content.js` also became explicit `window.toggleBootstrap = function () {...}` assignments, so the lookup by name is obvious to anyone reading it later.

Now for the bug. Look at that `null` in the old code. In the old API, a `null` tab ID meant ["the active tab of the current window"](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/tabs/executeScript). That's fine when you click the toolbar icon, since the tab you clicked on is the active one. But bootify also styles saved sites automatically: a small content script on every page checks the URL against your list and messages the background to inject Bootstrap. The background then injected it into `null`, the *active* tab, not the tab that sent the message. So if a saved site loaded in a background tab (say you middle-clicked a link), the CSS went into whatever tab you were looking at instead.

The new API doesn't let you be vague about it. `target.tabId` is required, so the port had to pick a tab on purpose: the clicked tab for the icon and context menu, and `sender.tab.id` for messages from the content script. So a bug that had been there for almost ten years got fixed because the new API wouldn't let it be written.

[back to top](#top)
{: .back-top}

## No more loading things from a CDN

The 2016 version loaded Bootstrap 3.3.6 from MaxCDN every time you toggled it on. The options page loaded it from the CDN too, and had this leftover CSP meta tag at the top:

{% highlight html %}
<meta http-equiv="Content-Security-Policy" content="default-src *; style-src 'self' http://* 'unsafe-inline'; script-src 'self' http://* 'unsafe-inline' 'unsafe-eval'" />
{% endhighlight %}

It looks like it allows anything from anywhere. It didn't actually do much, since a CSP in a meta tag can only tighten an extension page's policy, not loosen it, but it's not something I want sitting in an extension either.

Manifest V3 says ["all of your extension's logic must be part of the extension package"](https://developer.chrome.com/docs/extensions/develop/migrate/improve-security), and the content security policy for extension pages can no longer allow remote scripts. CSS isn't code, so a remote stylesheet on a web page isn't strictly banned, but there was no good reason to keep depending on a CDN from 2016 either. Now Bootstrap 5.3.3's CSS ships inside the extension, and both the options page and the injected pages use that copy.

For the options page that's just `<link rel="stylesheet" href="bootstrap.min.css">`. The injected pages are trickier, because the `<link>` tag lives in someone else's page, and a web page can't load files out of an extension unless the extension says it can. That's what the `web_accessible_resources` entry in the manifest is for. The content script gets the file's URL with `chrome.runtime.getURL('bootstrap.min.css')`, which looks like `chrome-extension://<id>/bootstrap.min.css`.

Going from Bootstrap 3 to 5 also meant touching a few class names. The options page used `col-md-offset-2`, which Bootstrap 4 renamed to `offset-md-2`, so the layout moved to a centered row. `col-sm-12 col-md-12 col-lg-12` still works in 5, but it got shortened to `col-12` while we were there.

[back to top](#top)
{: .back-top}

## Testing it without the store

You don't need to publish anything to try a V3 extension. In Chrome, go to `chrome://extensions`, turn on Developer mode, click "Load unpacked", and pick the folder. That's the fastest way to see manifest errors, and the "service worker" link on the extension's card opens DevTools for the background code.

For the PR, the agent tested it with [Playwright](https://playwright.dev/docs/chrome-extensions), which can load an unpacked extension and talk to its service worker. Extensions need a persistent context, and headless mode only works with the `chromium` channel:

{% highlight js %}
import { chromium } from "playwright"; // save as test.mjs

const ext = "/path/to/bootify";
const context = await chromium.launchPersistentContext("/tmp/profile", {
  channel: "chromium",
  args: [`--disable-extensions-except=${ext}`, `--load-extension=${ext}`],
});

let [worker] = context.serviceWorkers();
if (!worker) worker = await context.waitForEvent("serviceworker");

const page = await context.newPage();
await page.goto("http://localhost:8765/");

// Run code inside the extension's service worker, like a click on the icon would.
await worker.evaluate(async () => {
  const [tab] = await chrome.tabs.query({ url: "http://localhost:8765/*" });
  runInTab(tab.id, "toggleBootstrap");
});

await page.waitForSelector("#btspidnm", { state: "attached" }); // bootify's <link> tag
{% endhighlight %}

That covered toggling Bootstrap on and off, a saved site getting styled on reload, the options page saving its list, and no errors from the page or the service worker. It's a lot faster than clicking through it by hand every time, and it's the same kind of check I'd want on any PR an agent opens.

[back to top](#top)
{: .back-top}

## What I'd do differently

Other than the tab bug and the Bootstrap upgrade, the port kept the extension doing what it did in 2016. If I touch it again, these are the next things I'd change:

* **Use `insertCSS` and `removeCSS`.** `chrome.scripting` can [insert a stylesheet](https://developer.chrome.com/docs/extensions/reference/api/scripting) into a tab and remove it later. That would replace the whole `<link>` tag dance and the `web_accessible_resources` entry. That entry has a cost: Chrome's docs say no resources are web accessible by default because exposing them lets a malicious site fingerprint which extensions you have installed. Right now any site can check for bootify's CSS file. Setting `use_dynamic_url` would make that harder, but not exposing it at all is better.
* **Stop rewriting the page's body.** When bootify turns on, it wraps the page in a Bootstrap row by taking `body.innerHTML` and setting it back with extra divs around it. That throws away every event listener on the elements inside the body, so on anything more interactive than a plain document, things can stop working. It's fine on simple static pages, but it's the worst part of the extension by far.
* **Switch to promises.** Most `chrome.*` APIs return promises in V3, so the nested callbacks could become `await`s.

None of those were needed to get it working again, and I'd rather ship the small diff first and improve it after.

[back to top](#top)
{: .back-top}

## The short version

If you have an old V2 extension sitting around, here's the checklist I'd follow, based on what bootify needed:

1. Set `"manifest_version": 3` and load it unpacked. The errors will tell you where to start.
2. Rename `browser_action` to `action`, in the manifest and in code, and move URL patterns into `host_permissions`.
3. Switch the background to `"service_worker"` and get rid of anything that uses the DOM or `localStorage` there.
4. Replace `tabs.executeScript` with `scripting.executeScript`, add the `scripting` permission, and turn any `code` strings into `func` plus `args`. Pass a real tab ID everywhere you used to pass `null`.
5. Bundle anything you were loading from a CDN, and expose files to pages only if you have to.
6. Drop permissions you don't use while you're in there.

The listing isn't back in the Chrome Web Store yet. I still need to upload the new version from the developer dashboard and get it through review. Until then, the code and the "Load unpacked" steps are [on GitHub](https://github.com/JoshWein/bootify).

[back to top](#top)
{: .back-top}

## Sources

* [Manifest V2 support timeline](https://developer.chrome.com/docs/extensions/develop/migrate/mv2-deprecation-timeline), Chrome for Developers
* [Update your code (Manifest V3 migration)](https://developer.chrome.com/docs/extensions/develop/migrate/api-calls), Chrome for Developers
* [Migrate to a service worker](https://developer.chrome.com/docs/extensions/develop/migrate/to-service-workers), Chrome for Developers
* [Improve extension security](https://developer.chrome.com/docs/extensions/develop/migrate/improve-security), Chrome for Developers
* [chrome.scripting API reference](https://developer.chrome.com/docs/extensions/reference/api/scripting), Chrome for Developers
* [Manifest: web accessible resources](https://developer.chrome.com/docs/extensions/reference/manifest/web-accessible-resources), Chrome for Developers
* [tabs.executeScript()](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/tabs/executeScript), MDN
* [Chrome extensions](https://playwright.dev/docs/chrome-extensions), Playwright docs
* [bootify on GitHub](https://github.com/JoshWein/bootify), including the [Manifest V3 PR](https://github.com/JoshWein/bootify/pull/3)
