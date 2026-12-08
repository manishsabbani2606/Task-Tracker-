# Task-Tracker (Work Log)

A daily work log for tracking hours and tasks and sending a weekly report to your manager.
Live app: `worklog-cloud.html` (`index.html` redirects to it). Data is stored in Firebase (Auth + Firestore).

## Weekly report to your manager (free, no email service)
1. Log your clock in/out times and tasks each day.
2. On Friday, open **Weekly report**, enter your manager's name and email (saved to your profile), and pick which Outlook you use (default: Outlook on the web, work/school).
3. Click **Email to manager**:
   - **Outlook app**: downloads a `.eml` draft with the PDF report already attached. Open it, check it, and press Send.
   - **Outlook on the web** (work/school or Outlook.com): opens a new message with the email already written and downloads the PDF. Attach the PDF, then press Send. Web links can't attach files.

You can also export the week as **PDF** or **CSV**, or copy the email text.
