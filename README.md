# GAIL PNG Smart Management Portal

A responsive, local-first operations portal for GAIL PNG installation tracking at Arvind Oasis.

## Run locally

Serve this folder with any static web server, then open `index.html` in a modern browser. For example:

```powershell
python -m http.server 4173
```

Then visit `http://localhost:4173`.

## Data handling

- Imported records and import history are stored in the configured Firebase Firestore project. Realtime listeners refresh every connected portal automatically.
- The first recognised application-record worksheet is detected by column headers. Summary sheets are ignored.
- Workbooks are rejected as a whole if their record sheet lacks required headers or a row lacks both an application and BP number.
- Application number, BP number, and a valid canonical flat are all used to prevent duplicate application records.
- The portal generates the permanent 471-flat Arvind Oasis layout locally: block-specific ground-floor homes plus floors 1–19 with units 01–04. Dashboard registration totals are calculated from this layout and live Firestore applications.
- Imported flat numbers are canonicalized to `A-1403` form. Flat comparison and search ignore spaces, hyphens, and letter case.
- The application currently recognizes the supplied `BP NO LIST` structure: `ApplicationNumber`, `BpNumber`, `FirstName`, `HouseNo`, `Society`, `MobileNumber`, `EmailAddress`, `Status`, `MeterSerialNumber`, `PaymentPlan`, and `SDAvailable`.
- The import flow is staged: validate → detect duplicates → compare to Firestore → confirm → batched upsert. Existing records receive only changed nonblank fields.

## Note

The Excel parser and exporter use the SheetJS browser library loaded from cdnjs. For a fully isolated intranet deployment, vendor `xlsx.full.min.js` locally and replace the script source in `index.html`.
