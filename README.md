# SBAS Student Portal

A separate, read-only student portal for the existing Firebase project `sbas-2bfe2`.

## Features
- Student ID + guardian phone number matching (simple client-side check; no OTP or Firebase Auth)
- Student profile, exam results and printable marksheet
- Attendance, fee/payment records, published notices and class routine
- Responsive Bangla-first UI

## Step-by-step setup
1. Create a new empty GitHub repository, for example `sbas-student-portal`.
2. Extract this ZIP and upload the **contents** of the `SBAS-Student-Portal` folder to the repository root.
3. In Firebase Console, open project `sbas-2bfe2` → Firestore Database → Rules.
4. Back up the current rules, then review and publish the rules in `firestore.rules` if you accept public read access to the listed collections. This is intentionally a simple public-read configuration and exposes all documents in those collections to anyone; the portal does not provide real authentication or privacy protection.
5. In GitHub repository Settings → Pages, select deployment from the `main` branch and `/ (root)`, then save.
6. Open the generated GitHub Pages URL and test with a real Student ID and the guardian phone number saved on that student's Dashboard record.

## Data mapping
- `students`: `studentId`, `guardianPhone`, `nameBn`, `nameEn`, `className`, `roll`, `section`, `group`, `photoURL`, etc.
- `results`: Dashboard result records; `studentId` is the student's Firestore document ID, and `studentCode` may contain the visible Student ID.
- `attendance`: `studentId` is the student's Firestore document ID; `studentCode` may contain the visible Student ID.
- `fees`: linked by `studentId`, `studentCode`, or student name (depending on the existing record).
- `notices`: published notices for audience `সকল` or `শিক্ষার্থী`.
- `routines`: matched by the student's class label.

## Important
The phone-number check happens in browser JavaScript after reading the students collection. It is not secure authentication. With the included public rules, anyone can read all student profiles and records in the listed collections, not just their own. This follows the requested simple/no-security approach. Writes remain denied from this portal.

The package has been syntax-checked only. It has not been tested against live Firestore data. Some legacy records may use different field names and need mapping adjustments after testing.
