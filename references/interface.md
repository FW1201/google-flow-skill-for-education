# Flow interface map

Observed on 2026-09-30 in a signed-in Chrome session. Recheck every control before use.

## Project home

The Flow home page at `https://flow.google.com/` shows existing projects and **新專案**. A project has editable title, search, filter/sort, media grid, and navigation for **所有媒體**, **角色**, **場景**, **工具**, and **垃圾桶**. **新增媒體選單** exposed **上傳**, **新收藏**, **建立角色**, and **新場景**. Do not assume clicking a destructive menu item is needed for creation.

## Composer

The project composer asks **你想製作什麼內容？** and offers **在提示詞輸入框新增素材**, an **Agent / 代理指令** mode, **設定**, and **開始生成**. The asset picker offered categories **全部**, **圖像**, **影片**, **語音**, **角色**, **虛擬化身**, and **上傳的項目**, plus project selection, search, sort, and **上傳媒體檔案**. A project can have work sessions and session history.

### Direct generation (tested navigation)

Toggle Agent off, then open **設定觸發條件**. The panel exposes image/video mode, ratio, model and output count. In video mode it offers **影格** and **素材**. Omni 1.1 Flash showed 360p/720p and 4/6/8/10-second options. At 720p, 8 seconds, x1 the displayed cost was 12 credits; x2 was 24. In the tested account, Veo 3.1 Lite x1 showed 10 credits, Fast 20 and Quality 100. Veo removed the explicit duration/resolution controls; all downloaded examples were actually 8 seconds and 1280×720. Check cost again immediately before submission; these values are dated observations.

For a starting-image video, set **影片 → 影格**, click **開始**, choose an existing project image, enter the motion prompt and confirm model, 16:9, x1 and cost. The tested starting frame was cleared from the composer after submission, so add it again for the next comparison. **素材** is a distinct mode; do not assume a selected start frame persists when switching modes.

The tested image configuration Nano Banana 2, 16:9, x1 displayed 0 credits, generated one image and allowed original-size download. The input was an observed contenteditable ProseMirror div, not an accessibility textbox; see browser-recovery.md.

## Agent settings

The observed settings contained **生成前需確認** with **一律** and **永不**. The UI explicitly said **永不** allows the agent to generate media automatically and deduct credits. Image defaults had aspect ratios 16:9, 4:3, 1:1, 3:4, 9:16 and output count 1–4. Video defaults had 16:9 or 9:16 and count 1–4. Observed image model choices were Nano Banana Pro, Nano Banana 2, and Nano Banana 2 Lite. Observed video choices were Omni 1.1 Flash and Veo 3.1 Lite/Fast/Quality. These names and availability are account/version dependent; choose from live UI, never from this list alone.

## Custom tools

The **工具** page had **我的工具**, **社群**, and **範本**, with **新建**. The create-tool page accepted a natural language tool description and displayed starter ideas for time stretching, voiceover, and image filters. It stated tool creation currently required no credits. Check the live cost before creating; do not infer that running a created tool is free. Distinguish a created tool from media generated with that tool.

## Quality gates

For images, inspect subject, composition, legibility, exact Chinese text, ratio, and artifact size. For video, inspect duration, motion continuity, reference consistency, audio/dialogue/subtitles, and ending. For custom tools, inspect the generated UI and run a representative input before calling it usable. Report whether verification was visual in Flow, local after download, or both.

For actual coverage and untested gates, see [validation.md](validation.md).
