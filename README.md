# Training course schedule

A one-page web app that plans 4 technical training days a month, on **Tuesday + Wednesday of Week 1 and Week 3** (Week 1 = the first full Mon–Fri week of the month). It also prepares a reminder **3 days before** each session, in **English and Bahasa Melayu**.

## Features
- Sets the 4 dates automatically and flags clashes with Malaysian public holidays (2027 list preloaded and editable).
- Blocks a reminder until its course, Malay course name, time, venue and contact email are all filled in.
- Lists the reminders due this week, including overdue ones.
- Copy buttons, an email draft and a WhatsApp link for each message.
- A banner image for each session (PNG).
- A monthly PDF list: a summary page plus one page per session.
- Works on a phone.

## Data
Everything is stored in the browser (localStorage) on the device you use, and nothing is sent to a server. Use the same browser and device each time, or re-enter your settings on a new device.

## First use
1. Settings: enter your contact email, the default time and the default venue.
2. Course list: replace the sample courses with your own (paste from your PDF: `English | Malay | Trainer | Venue | Time`).
3. Holidays: remove the state holidays that don't apply to your office.
