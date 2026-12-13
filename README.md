# AI Chat Exporter

A Chrome extension that exports **ChatGPT** and **Claude** conversations to clean, professionally formatted PDF files.

**Version:** 1.0.5  
**Manifest:** Chrome Extension Manifest V3  
**Privacy:** Conversation processing and PDF generation run locally in your browser.

## Features

- Export conversations from ChatGPT and Claude.
- Collect older messages from virtualized conversation views, preserve message order, and remove duplicate extraction artifacts.
- Format headings, paragraphs, lists, tables, links, code blocks, quotes, images, and mathematical text.
- Choose light or dark PDF themes and A4 or Letter page sizes.
- Configure text size, filename templates, headers, footers, and page numbers.
- Include or exclude user messages, assistant replies, timestamps, code, and images.

## Installation

1. Download or clone this repository.
2. Open `chrome://extensions` in Google Chrome.
3. Enable **Developer mode**.
4. Select **Load unpacked**.
5. Choose the repository folder containing `manifest.json`.
6. Open a conversation on [ChatGPT](https://chatgpt.com) or [Claude](https://claude.ai) and refresh the tab if it was already open.
7. Use the floating **Export PDF** control on the page or the extension toolbar popup.

## Project structure

```text
ai-chat-exporter/
├── assets/                 # Extension icons and logo
├── background/             # Service worker and offscreen document management
├── content/                # Shared extraction engine and site adapters
├── fonts/                  # Bundled DejaVu fonts and licence
├── lib/                    # jsPDF library and licence
├── options/                # Extension settings page
├── pdf/                    # PDF generation and styling
├── shared/                 # Shared settings and utilities
├── popup.html
├── popup.js
├── popup.css
├── manifest.json
└── README.md
```

## How it works

- `content/common.js` contains the conversation extraction engine and page controls.
- `content/chatgpt.js` and `content/claude.js` adapt extraction to each supported website.
- `pdf/pdf-generator.js` and `pdf/pdf-styles.js` build and style the PDF.
- `pdf/offscreen.html` and `pdf/offscreen.js` provide the offscreen PDF generation context.
- `background/service-worker.js` coordinates offscreen processing and downloads.
- `popup.*` and `options/*` provide the popup and settings interfaces.

## Privacy and permissions

Conversation content is processed locally by the extension. The project is designed not to upload conversation content to an external server.

The manifest requests browser capabilities for storage, downloads, offscreen processing, scripting, and access to the supported ChatGPT and Claude websites. Review `manifest.json` for the exact permission and host declarations.

## Known limitations

- Font coverage includes Latin, Greek, Cyrillic, symbols, and mathematical characters. CJK, Arabic, and Devanagari characters may render as missing-glyph boxes; emoji are omitted.
- Mathematical content is represented as readable Unicode text rather than fully typeset equations.
- ChatGPT and Claude may change their page structure. If extraction stops working after a website update, the corresponding adapter may need selector updates.

## ChatGPT extraction notes

Version 1.0.5 uses explicit `data-conversation-role` markers to identify message roles and reads content from the corresponding message wrapper. This avoids treating a shared ancestor as an individual message and helps prevent user and assistant messages from being merged or misclassified. Existing rich-text PDF formatting is retained where available.

## Licences

Third-party components and bundled fonts retain their respective licence files:

- [jsPDF licence](lib/jspdf.LICENSE)
- [DejaVu fonts licence](fonts/LICENSE-DejaVu.txt)

## Repository

[GitHub: rahulravi1097/ai-chat-exporter](https://github.com/rahulravi1097/ai-chat-exporter)
