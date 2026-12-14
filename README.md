# PDF Manager

**A browser-based PDF workspace with Thai and English OCR**

PDF Manager brings common document tasks into one workspace. It was developed as a personal project to explore a practical workflow for handling PDFs locally in the browser, from organizing pages to reviewing OCR and exporting a searchable document.

**Project type:** AI-assisted personal project  
**Application:** Browser-based PDF toolkit  
**Latest documented release:** 5.4.2

The 5.4 series adds a tab privacy report with a JSON summary and optional comparison against a browser HAR capture. Version 5.4.2 updates the app icon to a silver stack of pages.

## The workflow

A user can open a document, arrange or extract pages, run Thai and English OCR, review recognized text, and export a searchable PDF or text file. The workspace also includes tools for merging PDFs, adding text and page numbers, working with forms, extracting tables to CSV, and preparing the application for offline use.

OCR results need review, and support varies by document and operation. The studio checks its network policy before opening documents and disables new recovery checkpoints in that tab. Reports summarize activity in the tab and data available in the selected capture.

## Design and technology

Document processing runs in the browser. The application is built with React and TypeScript, with Vite, PDF.js, pdf-lib, and Tesseract.js supporting the interface, PDF processing, and OCR. The project owner defined the requirements and provided feedback throughout development with AI assistance.

## Automated verification

**Latest check: PASS**  
**Completed:** 2026-12-14 12:27 UTC

The check uses synthetic PDF files with Thai and English text. It verifies that reviewed text remains associated with the intended pages after merging, reordering, rotation, and extraction. The check runs in the private project repository when its main branch is updated and weekly on Sundays at 02:00 UTC. This section is updated automatically with the outcome.

## Release qualification

For version 5.4.2, 840 Node tests, lint, type checking, and static package verification passed. The production offline manifest and app icon matched the local package byte for byte.

The automated check above covers one page-editing scenario. The release checks cover the version and workflows described here.
