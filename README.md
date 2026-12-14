# JEE Percentile Tracker

A static, mobile-friendly JEE Main marks-to-percentile estimator for 2025 and 2026, with locally saved attempt history and JSON export/import.

## Deploy on GitHub Pages
1. Create a new GitHub repository (Public is simplest).
2. Upload **all files inside this folder** to the repository root (not the folder itself).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select **main** and **/(root)**, then Save.
6. Wait for GitHub to publish the site. Open the URL on your phone.
7. In Chrome on Android, open the browser menu and choose **Install app** or **Add to Home screen**.

No build step, APK, GitHub Actions workflow, or server is required.

## Saving your history
Attempts are stored in the browser's local storage on the device where you use the app. Use **Export** to save a JSON backup and **Import** on another device/browser to restore it. Clearing browser data can erase local history, so export backups periodically.

## Estimation method and limitations
The app linearly interpolates between published shift-wise marks thresholds. NTA does not publish an official marks-to-percentile table for every shift. Data sources and coverage differ by year/session; April 2025 and April 2026 have fewer published threshold points than January 2026. Estimates are approximate and are not official NTA scores. The data is embedded in `app.js` and can be updated there.


## April 7, 2025 Morning Shift high-percentile data correction
The original dataset had only 99, 98, 95 and 92 percentile anchors for this shift. That made scores above 177 incorrectly display a capped 99.00. The updated dataset adds upper-range reference points: 99.9 at 240 marks, and an approximate 99.9406824 reference at 260 marks, plus intermediate 99.8–99.1 points. These are third-party published estimates, not NTA-issued marks-to-percentile conversions. The 260-mark reference is from a Sri Chaitanya IIT Academy rank/percentile table; the 99.9–99.1 marks are from a published April 2025 shift-wise table. Values between anchors are linearly interpolated and should be treated as indicative only.
