# BTEB Result Automation & Dynamic PDF Dashboard

An enterprise-grade automation workflow built with n8n that parses raw result PDFs from the Bangladesh Technical Education Board (BTEB), dynamically generates highly visual PDF dashboards using HTML/CSS, and emails them directly to the end users.

## 🚀 Key Features
* **Regex-Powered Extraction:** Accurately extracts "Current GPA", "Previous GPA", and "Referred Subjects" from complex and unstructured PDF texts.
* **Dynamic Visual Dashboard:** Automatically calculates grid dimensions and injects dynamic HTML/CSS to create beautiful result scorecards.
* **Headless PDF Generation:** Utilizes Gotenberg/Chromium API to seamlessly convert the dynamic HTML into high-quality PDF files.
* **Automated Email Delivery:** Automatically routes and emails the generated result PDF to the respective user.

## 🛠️ Prerequisites
* Self-hosted or Cloud instance of [n8n](https://n8n.io/).
* A running Gotenberg / Chromium server (for HTML to PDF conversion).
* Configured Gmail OAuth2 credentials in n8n.

## ⚙️ Setup & Installation
1. Download the `bteb-result-automation.json` file from this repository.
2. Open your n8n workspace and click on **Import from File**.
3. Once imported, update the `HTTP Request` node with your own Gotenberg server IP (`http://YOUR_SERVER_IP:3000/...`).
4. Re-authenticate the `Gmail` node with your own email credentials.
5. Activate the workflow! You can now use the built-in n8n form to upload a sample BTEB PDF and test the automation.

---
*System Architecture & Workflow Design by Atawur Rahman.*
