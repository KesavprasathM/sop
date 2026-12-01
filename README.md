I built a working version of the project, and all 20 automated tests pass. It also ran as a live server: a ticket search returned the right SOP and the PDF opened. It makes no outside API calls and uses no AI model or training. The full project is in sop-finder.zip.

How it works

The developer pastes the ticket details into a simple web page.
The system scores every active SOP in the Handbook on text similarity, keywords and error codes, title similarity, and application or category. An exact error code such as ERR-4021 gives a strong match.
It finds the SOP document in the central folder, using either the file name in the Handbook or the SOP ID inside the file name.
It opens the SOP in the browser read-only, with the confidence score and the reasons for the match.
If the best score is below the threshold (set to 0.50), it says “No relevant SOP is currently available for this ticket.”
What makes it industry-ready

Read-only: the SOP folder is mounted read-only in Docker. The app only receives an SOP ID, never a file path, so nobody can reach files outside the folder.
Access and audit: it works behind your company sign-in, has rate limiting, and keeps a log of every search and view. Passwords, emails and IP addresses are masked in the log.
Safe Handbook updates: it reloads the Handbook when the file changes. If someone saves a broken Handbook, the last good data stays active.
Accuracy tuning: scripts/evaluate.py runs your real past tickets and tells you the best threshold.
Offline: the page uses no outside fonts or libraries.
To use it with your Handbook

Export your SOP Handbook to a CSV or Excel file at a fixed location.
Map your column names in config.yaml.
Point sop_folder at the SOP folder.
Run the evaluation script on 30 to 50 real tickets and set the threshold.
What to know

The 100% accuracy in the sample run uses tickets I wrote for the demo. It says nothing about your data, so test with your real tickets.
Accuracy depends mostly on the Handbook. Each SOP needs a clear description plus keywords and error codes.
A browser can always save or print a PDF it displays. Nobody can edit the original SOP, but if you need to stop copies, add a watermark.
Showing Word files as PDF needs LibreOffice installed on the server.
Do you want me to update the proposal document with this implementation plan?
