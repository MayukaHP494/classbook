# Install ClassBook on your iPhone 15

It takes about 10 minutes, all of it on your Windows PC and iPhone. You don't need a Mac or the App Store.

## 1. Put the app online with GitHub Pages (free)
1. Go to github.com and sign in. You already use it for your portfolio.
2. Click **New repository**. Name it `classbook`, choose **Public**, then click **Create repository**.
3. Click **uploading an existing file**. Drag in all 6 files from this folder: `index.html`, `manifest.json`, `sw.js`, `icon-180.png`, `icon-192.png` and `icon-512.png`. Then click **Commit changes**.
4. Open the repository's **Settings → Pages**. Under "Branch", choose **main** and **/ (root)**, then click **Save**.
5. Wait 1–2 minutes. Your app will be at **https://mayukahp494.github.io/classbook/**

Your class and fee data is NOT uploaded anywhere. The website only holds the empty app. Everything you enter stays on your phone.

## 2. Add it to your iPhone Home Screen
1. Open that link in **Safari**. It must be Safari, not Chrome.
2. Tap the **Share** button (the square with an up arrow).
3. Tap **Add to Home Screen → Add**.
4. Open **ClassBook** from its new icon. It opens full screen like a normal app and works offline.

## 2b. Move the data you already entered onto your iPhone
Data you typed into the preview or on another device does not move across by itself. Each copy of the app keeps its own data. To bring it over:
1. Where your data is now: open **⚙︎ Settings → 📋 Copy all my data**.
2. Paste it into WhatsApp ("Message yourself") or Notes and send it to your iPhone.
3. On the iPhone, open ClassBook from the Home Screen. Copy that message, then go to **⚙︎ Settings → 📥 Paste data from another device → Restore**.
Your classes, students, fee records, expenses and tasks will all come across.

Updating the app later (uploading a new index.html) never deletes your data.

## 3. Turn on the 7 AM reminder and the class alerts
1. In ClassBook, tap **⚙︎ Settings**. Set the morning brief time (07:00) and pick your class reminders (45 min and 30 min are on by default). You can also just tap the 🔔 card on the Today screen.
2. Tap **📅 Add reminders to iPhone Calendar**, then tap **Add All**.
3. Every morning you'll get a notification like
   "☀️ 4pm A/L Combined Maths, 7pm O/L Grade 10 · 1 task · 6h free",
   plus an alert before each class.
4. When your classes or tasks change, delete the old ClassBook events and add them again.
   Tip: create a calendar named "ClassBook" in the Calendar app first and put the events there. Then you can delete that calendar and re-add everything in one go.

## How fees work
- Each class is one student. Set the **fee per class**, and add the student's phone if you want WhatsApp reminders.
- On the **Today** screen, each class has student name buttons. Tap a name to go **unpaid → ✓ paid → ✕ absent**. Absent means no fee is due for that day.
- Press and hold a name to type a different amount (for example, a part payment) or to add a note.
- If a class didn't happen, tap **Class not held?** on that class. That day won't count for fees, and the time shows as free.
- The **Fees** screen shows the month's total, **who owes and how much** (with a WhatsApp Remind button), and every class day with its payments.

## Money dashboard
- Open the **Money** tab and switch between **Weekly** and **Monthly**. Use ‹ › to look at earlier weeks or months.
- **Class income is worked out automatically** from the students you mark as paid. Unpaid fees aren't counted until they're paid.
- Add **expenses** (transport, printing, data, food and so on) and any **other income** (for example, paper marking) with the ＋ button.
- **How often?** choose One time, Daily, Weekly or Monthly. Regular expenses are entered once and counted automatically. Open one and tap **Stop repeating** when it ends.
- Tap a bar to see that day or week. Tap a month in "Last 6 months" to open it.

## Did I do the class? (Week tab)
- Open **Week → ✅ Classes done** to see every class this week, with a big button next to each one.
- Tap it: **Mark done → ✓ Done → ✕ Not held → back**. Past classes you haven't ticked show as **Did it?** in orange.
- "Mark all past classes as done" ticks the whole week in one tap.
- On the **Today** screen, each class also has a **Mark done** button.
- Ticks start from the day you first open this version. There's no past data, and nothing is ticked automatically.
- **Physical classes:** ticking ✓ Done also marks the fee received that day. Changing it back removes that payment.
- **Fees tab (weekly):** every class has two buttons, **Class done?** and **Paid?**. Ticking Done also marks it paid; tap ✓ Paid to undo.

## Online classes from Google Sheets
- Online students are set up as **🌐 Dates vary** classes, each linked to its payment sheet.
- When you open the app (or tap **Settings → 🔄 Sync from Google Sheets**), it reads each sheet:
  - a new row → that class day is added
  - "Paid (LKR …)" → marked paid with that amount
  - "Not Yet (LKR …)" → shows as unpaid
  - old paid history from before you started is not imported
- For the app to read a sheet, set it to **Share → General access → Anyone with the link → Viewer**.

## 4. Back up your data
Your data lives only on your phone, so if you delete the app icon, the data goes with it.
Every few weeks, go to **Settings → Save backup file** and save it to Files or Google Drive. You can bring it back with **Restore from backup**.

## Updating the app later
Upload a new `index.html` to the same GitHub repository. The app picks it up the next time you open it with internet, and your data stays.
