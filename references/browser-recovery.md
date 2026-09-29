# Browser operation and recovery

Use the browser provider already bound to the user's Flow tab. Reconnect to the same tab after a tool reset; inspect its authoritative state before resubmitting anything.

## Composer missing from accessibility tree

In the observed interface the prompt appears as a container, not a textbox. Read-only DOM inspection found one `div[contenteditable="true"]` with class ProseMirror. The supported locator's fill operation successfully entered text. Reinspect if the page changes; do not assume uniqueness in an editor with multiple panes.

## Panels and model changes

The account panel persisted across route changes; Escape did not close it. A fresh screenshot revealed its top-right close icon. Close the observed panel and re-read the UI before continuing.

Switching from Omni to Veo Quality removed explicit resolution/duration selectors, while the composer summary still displayed the preceding values. Trust available controls cautiously and verify actual output metadata after download. Do not report inherited summary text as an independently confirmed model capability.

## Asynchronous work

Record the job/card/tool handle on submission. Observe progress with reasonable spacing; use the wait for independent local documentation work when safe. Keep an active tool-builder page open until it reaches a saved result. On an observation timeout, inspect the same handle. Retry only after a terminal failure or missing result is verified and the retry remains within authorization and budget.

## Download observation timeout

A tested 1K image download completed into Downloads even though the browser download-event wait timed out and reset the session. Check the site's download state or the specific newly downloaded file before clicking again. Where the environment permits local file inspection, verify name, timestamp, file signature, size and dimensions. Copy verified deliverables to the task artifact directory; do not sweep unrelated downloads into the task.

Use the browser's supported file download controls or media-download API. Do not scrape credentials or replay hidden service endpoints to work around the UI.

## Rejected operations

An automatic-review rejection of a 12-credit generation is an authorization gate, not a technical click failure. Preserve the prepared request, explain the exact rejected action and ask for the necessary explicit authorization. Do not submit it through another browser, agent mode, connector or hidden endpoint.
