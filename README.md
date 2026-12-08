# Task-Tracker (Work Log)

A daily work log for tracking hours and tasks and sending a weekly report to your manager.
Live app: `worklog-cloud.html` (`index.html` redirects to it). Data is stored in Firebase (Auth + Firestore).

Step-by-step technical guide: [PDF](docs/Work_Log_Technical_Guide.pdf) · [Word](docs/Work_Log_Technical_Guide.docx)

## Weekly report to your manager (free)
1. Log your clock in/out times and tasks each day.
2. On Friday, open **Weekly report**. Enter your manager's name and email once (saved to your profile). The subject is generated for you; reword it once and later weeks keep your wording with their own dates.
3. Pick how to email it, then click **Email to manager**:
   - **Gmail, PDF attached automatically** (recommended for a personal Google account): signs in to your Google account, creates a draft in your Gmail with the PDF attached, and opens it. You press Send. Needs a one-time free OAuth client ID from Google Cloud (Web application, authorized redirect URI `.../auth-redirect.html`, Gmail API enabled, yourself as a test user): paste it into `GMAIL_API.clientId` in `worklog-cloud.html`.
   - **Gmail on the web**: opens a new Gmail message with the email written and downloads the PDF for you to attach. This is the default until the client ID is set.
   - **Outlook, PDF attached automatically**: signs in to your Microsoft account, creates a draft in your Outlook with the PDF attached, and opens it. You press Send. Needs a one-time free app registration: paste its Application (client) ID into `MS_GRAPH.clientId` in `worklog-cloud.html`, with `auth-redirect.html` as its SPA redirect URI.
   - **Outlook on the web**: opens a new message with the email written and downloads the PDF for you to attach.
   - **Outlook app**: downloads a `.eml` draft with the PDF attached.

You can also export the week as **PDF** or **CSV**, or copy the email text.
