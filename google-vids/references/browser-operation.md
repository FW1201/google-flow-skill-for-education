# Browser operation and automation choice

## Start from the user's live session

For a Google Vids task in a browser already open for the user, first identify the correct browser and tab. Read the accessibility tree or DOM snapshot and screenshot when layout matters. Confirm home screen versus editor, project identity, and visible controls. After every operation that changes the page or selection, take a fresh snapshot before planning the next action.

Prefer semantic accessible names/roles or current locator references. Use screenshots and coordinates only when the control has no usable semantic target. Do not use private IDs, account names, session URLs, or transient locator references in reusable skill instructions.

## Playwright CLI versus Computer Use

Playwright CLI can provide repeatable locators, compact snapshots, browser sessions, traces, screenshots, and recorded actions. This may improve repeatability for stable DOM controls and scripted sequences. It does not make Google Vids' canvas/timeline interactions deterministic, and a separate browser context may not have the user's Google login, open project, or browser extensions.

Prefer Computer Use when the task must operate the user's existing authenticated Chrome session, when the editor depends on canvas/timeline coordinates, or when the Playwright CLI cannot attach to the same session. Prefer Playwright CLI only after verifying that it is connected to the intended authenticated session and that the targeted controls are exposed reliably. For drag-heavy timeline edits, keep actions small and inspect the rendered result after each drag.

### Recorded environment check (2026-10-30)

The current Google Vids tab was visible in Chrome through Computer Use and exposed a readable accessibility tree: the page was the Vids home screen, with one recent project listed. The editor itself was not opened, so no editing control was live-tested.

The official Microsoft `@playwright/cli` package was invoked through `npx` and its CLI was available. Attempting to attach to the current Chrome profile with `playwright-cli attach --extension=chrome` failed because the Playwright extension was not installed in that Chrome profile. No extension was installed and no Vids content was changed. This result does not establish that Playwright CLI is generally less stable; it establishes that it could not access this authenticated session in the current setup. For this environment, Computer Use was the working route. Re-evaluate if the supported extension/connection is installed and approved for the same profile.

Do not install a browser extension, copy login cookies, or create a second authenticated session just to bypass this limitation. If an automation method requires new access, use the appropriate user approval flow.

## Official CLI references

- [Microsoft Playwright CLI](https://github.com/microsoft/playwright-cli)
- [Playwright CLI documentation](https://playwright.dev/docs/cli)
