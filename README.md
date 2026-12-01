# AsthraWorks Invoice Intelligence V2 (standalone Vercel build)

This package is a separate deployment candidate. It does not overwrite or modify the existing AsthraWorks production website.

## What changed
- Keeps the supplied HTML design, theme switch, synthetic sample invoices, PDF preview, field editing, validation, exception review and exports.
- Removes Claude Artifact-only `window.claude.use(...)` dependencies.
- Uses a Vercel serverless endpoint at `/api/invoice-extract` and the server-side `GROQ_API_KEY`.
- Sends selectable PDF text or an uploaded PNG/JPG/WebP image to Groq.
- Uses ordinary browser downloads for CSV and JSON.
- Adds basic CSV formula-injection protection.
- Adds a separate Dashboard view with invoice KPIs, monthly processing trend, supplier spend summary, recent-invoice search and status filter.
- Adds browser-local activity tracking for extracted and approved invoices; the dashboard reflects activity on that browser only. Open and resolved exceptions are counted separately. Test

## Deploy as a separate Vercel project
1. Create a new Git repository or project directory from this folder. Do not replace your existing production project.
2. In Vercel, import this folder as a **new project** and deploy it to a preview URL first.
3. Add `GROQ_API_KEY` to the new project's Environment Variables (Production and Preview as needed).
4. Optional: set `GROQ_VISION_MODEL` if your Groq account uses a different currently available vision-capable model. Default: `qwen/qwen3.8-27b`.
5. Redeploy after adding environment variables.

## Supported in this first standalone version
- Synthetic sample invoices (sent as text to the API).
- PDFs with selectable text (first page only; PDF text is extracted in the browser).
- PNG, JPG and WebP invoice images (sent to the vision model).

Scanned/image-only PDFs are intentionally not supported yet. Save the first page as an image and upload it instead. Multi-page extraction, server-side/shared persistence, authentication, duplicate detection, and ERP integration are not included in this phase.

## Dashboard behavior
- The app opens on the Dashboard. Use **Invoice processing** or **Process new invoice** to open the existing invoice workflow.
- After extraction, an invoice appears as **Pending review**. After approval, it appears as **Approved**.
- Activity is stored in the browser's local storage (up to 100 records). It is not shared between users, browsers, or devices and may be cleared by the user/browser. This is a demo dashboard, not a production multi-user reporting database.

## Test checklist
- Open each of the three sample invoices and run extraction.
- Upload a selectable-text PDF and a clear invoice image.
- Test a non-invoice image/document and confirm it is rejected.
- Edit a field, verify subtotal/tax checks, acknowledge exceptions, approve, and download CSV/JSON.
- Confirm browser DevTools Network does not expose the Groq API key.

## Important
This is an implementation candidate, not a live-tested production deployment. The Groq model availability and vision support depend on the models enabled for your Groq account. Verify with the Vercel preview before assigning a production domain.
