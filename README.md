# RoomLog

A webcam room-activity monitor that runs in the browser.

- Takes a photo of the room every minute (1, 2 or 5 minutes in Settings)
- Claude describes what the person is doing and logs it
- Every 6 hours (00:00, 06:00, 12:00, 18:00) it writes a report of time spent per activity

## How to use

1. Open the link in Chrome or Edge on the computer with the webcam.
2. Click **Settings** and paste a Claude API key (get one at https://console.anthropic.com → API keys). It is saved only in this browser.
3. Click **Start monitoring** and allow camera access.
4. Keep the tab open and the computer awake. Photos are only taken while the tab is open.

## Privacy

Each photo is sent to Anthropic's API to be analyzed. The log, reports and small thumbnails are stored only in this browser (thumbnails are deleted after 3 days by default; choose "Don't keep photos" in Settings to keep none). Use **Export data** to save a copy.
