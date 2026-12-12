# Validaro

**E-Invoice Validation. Simplified.**

Validaro is a self-hosted web application for checking electronic invoices. It uses Phorm for server-side validation of XML invoices and hybrid PDFs.

## Install

Download the Docker Compose bundle from the [latest release](https://github.com/Bormy1996/validaro/releases/latest). Extract it and follow its README. The bundle runs Caddy and Phorm on Linux x86-64 or ARM64 and pins both images by digest.

ZIP, RAR, EML and MSG files are opened in the browser. The browser sends complete XML and PDF documents to the validation service. The bundle includes privacy guidance for operators and instructions for attaching an operator privacy policy. Use synthetic invoices to verify your installation before accepting real data.

The bundle includes third-party notices and source links. Validaro has no general project license.
