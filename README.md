# Pathway-Elective-Lab

A single web page for NHS service teams to map an elective pathway (RTT, diagnostics or cancer), see how it is likely to perform, and test what a change would do: more clinics, a triage step, straight-to-test, treat in turn, or meeting GIRFT and NHS England standards.

It is a prototype for discussion. Results are modelled estimates, not forecasts.

# Data and security
No API keys, tokens or passwords are in the page. It doesn't call any AI service or other API.
Nothing typed into the page is sent anywhere. All calculations run in the user's browser.
Work is saved only in that browser on that device (localStorage, key pfl5). To share or move a pathway, use Save / load on the map, which gives a block of text to copy.
The only outside request is a Google Fonts stylesheet (Source Sans 3). If it is blocked, the page falls back to Arial. To remove it, delete the two <link> lines that mention fonts.googleapis.com near the top of index.html.
Links to NHS England guidance open in a new tab only when clicked.
The AI step is optional and happens outside the page: Copy AI prompt puts a prompt on the clipboard for the user to paste into their organisation's approved AI tool. Don't include anything that could identify a patient.

# How it works (for users)

 Tab 1 – Current state, working down the page:

Name the pathway and choose a starting point. Choose the specialty (this sets which GIRFT handbook is used later), an optional sub-specialty and a pathway name. Then pick RTT, Diagnostics, Cancer or Blank to load a starter, or use Load example under a card for a worked example.

Describe your pathway. Optional: write it in your own words, copy the AI prompt, and paste the AI's reply back into box B.

Check the map. Drag steps, tap to edit, and connect arrows. Use Fit to width to see the whole pathway.

Enter your numbers. Referrals, clinics or lists a week, patients per clinic, weeks run a year, DNA rate, waiting list size and longest wait.

Check the measures and targets, including the share of patients seen strictly in order of referral (30% matches the national RTT pattern).

See how the pathway performs now. Enter your actual figures and press Match my actual figures so the model starts where your service is today.

Check against national standards.

GIRFT Further Faster handbook standards and checklist for the chosen specialty.

NHS England best practice timed pathways for cancer.

National diagnostic standards for imaging reporting and endoscopy.

# Tab 2 – What if: change numbers, add a triage step, send patients straight to a later step, switch on treat in turn, apply unmet GIRFT or diagnostic standards, or ask What would it take? to find the extra clinics needed to hit a target. Export a slide image (PNG), a map image or print.

White input boxes are for your figures. Dashed yellow boxes are empty and the page is using a guess.
The model in brief

Each patient is simulated day by day. Slots are spread across weekdays and scaled by weeks run a year, and routes are chosen by their percentages.
A set share of slots goes to the longest waiter. The rest are booked in a looser order, standing in for clinical priority, patient choice and short-notice slots.
Tested against the national RTT waiting list (NHS England, September 2026: median 12.2 weeks, 92nd percentile 37.7 weeks). With 20–30% of patients seen strictly in order of referral, the model matched the national pattern of waits to within 1–2 percentage points.

Differences smaller than normal run-to-run variation are shown as "no real difference".

Limitations:
  No clinical prioritisation by patient.
  Patients in one pathway don't compete for shared clinic capacity with other pathways.
  No targeted clearance of the longest waiters.
  Treat results as a guide to the direction and size of a change.
Sources built into the page:
  GIRFT Further Faster handbooks. National master versions (no trust data), August 2024 to March 2026, for 17 specialties plus Anaesthesia, Perioperative Medicine and Theatres. Each standard is referenced to its handbook
  NHS England best practice timed cancer diagnostic pathways: skin, lung, oesophago-gastric, prostate, colorectal, head and neck, gynaecology, breast, HPB and urology.
  NHS England:
  Diagnostic imaging reporting turnaround times (August 2023).
  Prioritising new diagnostic capacity for cancer services (10-day benchmark).
  GI endoscopy networks development framework.

2026/27 national targets used as defaults: RTT 70%, DM01 86%, FDS 80%, 62-day 80%. All targets can be edited in step 5.
