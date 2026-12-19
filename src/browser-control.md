# Control browsers and capture pages

Choose a control mechanism and its browser state together. A browser name alone does not establish whether an agent sees a fresh profile or an existing signed-in session. These are source-reviewed references, not an adoption decision.

## Control surfaces

- [Ardia CLI documentation](https://github.com/ardia-browser/plugins/blob/main/plugins/cli/docs/cli.md) describes `ardia browse`, which drives a running Ardia through its own CDP client, and `ardia computer`, which uses Cua Driver for native apps. The CLI is an Ardia plugin on supported platforms, not a generic command for every browser. See also the [discovery post](https://x.com/QuinnyPig/status/2134034382126223717).
- [OpenCode's current tools documentation](https://opencode.ai/docs/tools/) describes a browser namespace for its desktop-attached browser. [MCP servers](https://opencode.ai/docs/mcp-servers/) and plugins can add different tools. An earlier observed OpenCode session used Firefox, but the available evidence does not identify which launcher, plugin or MCP server supplied it. Do not attribute its profile behavior to OpenCode core.
- [ChatGPT's browser extension](https://help.openai.com/en/articles/20001277-using-the-built-in-browser-in-the-chatgpt-desktop-app) can use an explicitly connected Chrome profile's tabs, cookies, sign-ins and extensions, subject to access permissions. The desktop built-in browser has its own state. [Cloud browser](https://help.openai.com/en/articles/20001280-using-cloud-browser-in-chatgpt) runs on a separate computer with its own cookies and sign-ins; it does not inherit the device's history, extensions or sessions.

## Profiles depend on the driver

| Mechanism | Profile choices and consequences |
| --- | --- |
| [Firefox geckodriver](https://source.firefox.dev/docs/testing/geckodriver/Profiles.html) | By default it creates a temporary profile and removes it when the session expires, although interruption can leave it behind. A prepared profile can be used in place or supplied as a ZIP. The in-place profile can contain its own history, extensions, cookies and logins and can be modified; a supplied copy is separate, and usable sign-ins are not guaranteed to survive copying. This describes geckodriver, not every Firefox integration. |
| [Playwright persistent context](https://playwright.dev/docs/api/class-browsertype#browser-type-launch-persistent-context) for Firefox or Chromium | A named user-data directory persists session data; an empty path creates a temporary one. A dedicated profile starts without the primary profile's history, extensions, cookies or sign-ins unless explicitly configured. Browsers do not allow simultaneous instances using the same directory. Copying is a separate snapshot, not live synchronization; encrypted credentials and extension state may not transfer. |
| [Chrome remote debugging](https://developer.chrome.com/blog/remote-debugging-port/) | Since Chrome 136, the port and pipe switches are ignored for the default data directory; use a separate directory for that mechanism. Chrome for Testing has different documented behavior. [Chrome DevTools MCP](https://developer.chrome.com/blog/chrome-devtools-mcp-debug-your-browser-session) also documents a user-enabled, consent-based connection to a running Chrome from version 144, distinct from starting a debugging port against the primary profile. |
| [Edge DevTools MCP](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/devtools-mcp-server) | Microsoft's current guide documents a separate directory for flag-based debugging, and a separate user-enabled `edge://inspect` route for connecting to a running default profile. The latter grants access to that profile's live session; review the selected account and scope. |

A browser extension attached to a profile and a WebDriver-launched temporary profile therefore have different data and authority. A copied profile may contain sensitive cookies and history even if a login no longer works. Use a dedicated test profile for repeatable tests; verify the actual browser version and driver behavior instead of assuming all Chromium builds have identical restrictions.

## Capture and layout

[Playwright screenshots](https://playwright.dev/docs/screenshots) can capture a page or a chosen element. Fix viewport, scale, theme, fonts and loading state, then inspect the output for clipping and unexpected account data. A screenshot is pixels at one moment, not a semantic record of the page.

The SFM 4.35.0 changelog video project in [Teamy Storytelling](https://github.com/TeamDman/teamy-storytelling) has a local uncommitted `capture-github-issues.cjs` script. It launches headless Edge through Playwright, captures issue/PR pages and records dimensions in a manifest. Its injected CSS hides navigation and sidebars; it also removes sidebar elements and empty wrappers, then adjusts grid, flex and width constraints up the content ancestry to reclaim the reserved gutter. Hiding alone can leave layout space; removal and reflow change the presentation and must be checked against the source page. This is an observed local script, not a public permalink or a reusable stable GitHub API; selectors can drift.

For desktop-level observations and actions beyond a browser, see the independent [computer-use survey PR](https://github.com/TeamDman/teamy-docs/pull/15) and [screen capture](screen-capture.md).
