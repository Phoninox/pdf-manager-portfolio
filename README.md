# PDF Manager

**A browser-based PDF workspace with Thai and English OCR**

PDF Manager brings common document tasks into one workspace. It was developed as a personal project to explore a practical workflow for handling PDFs locally in the browser, from organizing pages to reviewing OCR and exporting a searchable document.

**Project type:** AI-assisted personal project  
**Application:** Browser-based PDF toolkit  
**Latest documented release:** 4.5.0

## The workflow

A user can open a document, arrange or extract pages, run Thai and English OCR, review recognized text, and export a searchable PDF or text file. The workspace also includes tools for merging PDFs, adding text and page numbers, working with forms, extracting tables to CSV, and preparing the application for offline use.

OCR results need review, and support varies by document and operation. The app offers optional recovery in the browser. When enabled, the recovery checkpoint is stored without encryption and may contain original document data.

## Design and technology

Document processing runs in the browser. The application is built with React and TypeScript, with Vite, PDF.js, pdf-lib, and Tesseract.js supporting the interface, PDF processing, and OCR. The project owner defined the requirements and provided feedback throughout development with AI assistance.

## Automated verification

**Latest check: PASS**  
**Completed:** 2026-11-29 09:49 UTC

The check uses synthetic PDF files with Thai and English text. It verifies that reviewed text remains associated with the intended pages after merging, reordering, rotation, and extraction. The check runs in the private project repository when its main branch is updated and weekly on Sundays at 02:00 UTC. This section is updated automatically with the outcome.

## Release qualification

The documented 4.5.0 release passed 827 Node tests, lint, type checking, build, and release verification. Browser qualification included a searchable PDF page extraction and an OCR review-to-CSV workflow using synthetic files. Previously excluded runtime network privacy checks were not run for that release.

The automated check above covers one targeted scenario. The release qualification is a historical result for version 4.5.0 and does not establish compatibility with every PDF.
