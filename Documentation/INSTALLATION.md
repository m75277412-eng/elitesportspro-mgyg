Installation Guide

## Requirements

• Visual Studio Code
• Live Server Extension
• Modern Web Browser

## Installation

1. Download the ZIP file.
2. Extract the project.
3. Open the project in VS Code.
4. Install Live Server.
5. Open index.html with Live Server.

## Customization

• Change Website Name → index.html
• Change Images → images/
• Change Colors → css/style.css
• Change Contact Information → contact.html

## Project Structure

index.html
gallery.html
contact.html
success.html

## Support

For any technical support, contact the developer.


## PWA

For GitHub Pages, keep `manifest.json` and `service-worker.js` in the project root.
The service worker is intentionally root-scoped so it can control the whole site.

## Forms

To enable direct Web3Forms delivery, replace the placeholder Access Key in
`javascript/script.js` with the buyer's own Web3Forms key. Do not share your
personal Web3Forms key with a buyer; the buyer should create and use their own key.
