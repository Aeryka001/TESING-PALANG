# Attendance Monitoring Website

A QR-gated attendance website with server-side roster, schedule, location, and token validation. Attendance records are sent to the configured Google Sheet.

## Features

- Select a course and year/block loaded from Google Sheet roster tabs
- Verify the submitted name against the selected roster tab
- Choose `Time In` or `Time Out`
- Time is captured automatically
- A rotating, short-lived QR code gates access to the form
- Browser geolocation confirms campus distance and requires 75m or better accuracy
- Attendance data is sent to your spreadsheet backend
- Admin-only restriction overrides and schedule management

## Files

- `index.html` — page layout and form
- `styles.css` — UI styling
- `app.js` — location check, time update, form submission

## Setup

1. For local testing, serve the files over HTTP, for example at `http://localhost:8000`. Do not open `index.html` directly as a `file:///` page. If phones will scan the QR, use the computer's LAN address instead, such as `http://192.168.1.25:8000`, and make sure the phone and computer share the same network.
2. Configure the Google Apps Script or REST endpoint to receive POST requests.
3. Replace `GOOGLE_SCRIPT_URL` in `app.js` with your deployed script URL.
### Deploy the authenticated Apps Script backend

1. Open `Code.gs` in Google Apps Script and create a project for the same Google account that owns the attendance sheet.
2. Run `configureScriptProperties` once, then edit the properties in **Project Settings > Script properties**:
  - `ADMIN_PASSWORD`: replace the setup placeholder with a strong password
  - `SHEET_ID`: `1gXRMRzO-3itgpHPQee467-dAoxArH3iwCSTq_FOM1n0`
  - `QR_SECRET`: optional; the backend generates one automatically if missing
3. Deploy as **Web app**, execute as **Me**, and allow access for the users who need the attendance page.
4. After changing `Code.gs`, create a new deployment version or update the existing deployment. The deployed version must include the JSONP `doGet` handler; otherwise the old CORS error will continue.
5. Copy the deployed `/exec` URL into `GOOGLE_SCRIPT_URL` in `app.js`.
6. Reload the attendance page and verify admin access. The browser no longer needs to contain the real admin password.

If the admin page is opened at a URL different from the user URL, set `PUBLIC_APP_URL` in `app.js` to the reachable `index.html` URL. The QR code uses that URL and adds the short-lived access token automatically. For phone testing, `PUBLIC_APP_URL` must be the computer's LAN address, not `localhost`.

The admin login, schedule controls, and attendance submission use JSONP because Google Apps Script web apps do not provide the CORS response headers required by browser `fetch` calls from a local static server. The page now waits for the Apps Script response before showing success; backend validation errors are shown as rejected submissions.

## QR access

The administrator opens the normal deployed page, clicks **Admin**, verifies the admin passcode, and selects **Generate / show QR code**. The QR code is server-signed, rotates every 30 seconds, and expires after 45 seconds. Students scan it with their phone; the scanned URL opens the form. The backend checks the token again when the form is submitted, so an expired or copied token is rejected.

The QR display should be shown only at the validated attendance venue. QR generation is protected by the admin token. A QR code alone cannot prove where it is physically displayed.

## Admin access

The attendance form includes an **Admin access** section. After entering the configured passcode, an admin can override all restrictions, select individual restrictions, or change the attendance schedule:

- **Override all restrictions** bypasses the location, attendance-time, and device submission-lock checks.
- **Override location restriction** allows submission when location is unavailable or outside the configured radius.
- **Override attendance time restriction** allows submission outside the configured attendance schedule.
- **Override device lock** bypasses the device's one-hour submission lock while location remains required.

These controls are not enabled for regular users. After an admin-authorized submission, the admin section automatically closes and all override selections are cleared. A successful submission is shown on screen and the latest entry is displayed below the form.

### Change the schedule

After admin verification, edit the four opening and closing time pairs and select **Save schedule**. The schedule uses Philippine time (`Asia/Manila`) and is stored centrally by the Apps Script backend. **Reset default schedule** restores the original windows.

The included `Code.gs` backend provides authenticated schedule read/write endpoints. Schedule changes are stored in Script Properties and affect users on different devices after they reload the page. Admin tokens expire after 15 minutes.

## Google Sheets Integration

1. In the configured spreadsheet, create one roster tab per course and year/block. The tab name must exactly be the selected values joined by one space, such as `BSIT 1st`, `BSIT 2nd`, `BSCE 1A`, or `BSCE 1B`.
2. Put `Student ID No.` and `Name` headers in the first row and one student per row. `Full Name` or `Student Name` are also accepted for the name header; `First Name` and `Last Name` columns are supported as an alternative.
3. Each roster tab must contain these columns in its first row, in this order: `Student ID No.`, `Name`, `Date`, `Time In`, `Location`, `Time Out`, `Location`.
4. Attendance updates the selected student's existing row in that roster tab. It does not create a new file, sheet, or attendance row. `Date` receives only the Philippine date; `Time In` and `Time Out` receive only the time; each status writes its GPS coordinates to the `Location` column immediately after that status.
5. Deploy `Code.gs` as a web app, executing as the spreadsheet owner, and allow the attendance page users to access it.
6. Use the deployed `/exec` URL as `GOOGLE_SCRIPT_URL`.

## Notes

- Geolocation requires HTTPS or localhost.
- If you need to add more users, edit the `<select>` options in `index.html`.
- The script will only enable submission when the user is within the allowed office radius and the browser reports accuracy of 75m or better. The server repeats both checks.
- Regular attendance is open only during these Philippine time windows (`Asia/Manila`, UTC+8): `07:40–08:50`, `11:35–12:45`, `13:15–13:50`, and `15:30–17:00`. The closed periods are enforced automatically, even if a device is set to another timezone.
- Admin authentication, roster checks, QR validation, schedule changes, time validation, and location validation are performed by `Code.gs`. Keep `ADMIN_PASSWORD` and `QR_SECRET` only in Apps Script Script Properties.
- Browser geolocation cannot reliably detect every VPN, rooted-device mock location, or GPS-spoofing tool. This implementation rejects browser mock-location signals, poor accuracy, stale readings, and implausible reported movement; the server repeats those checks. VPN/proxy detection requires collecting the user's public IP and querying an external IP-risk service. Apps Script does not expose enough request metadata to guarantee VPN detection by itself, and an external service would require an API key, privacy disclosure, and a policy for shared/mobile IP false positives.

`Code.gs` is the complete Apps Script backend for this project. Do not combine it with the old anonymous example endpoint.
