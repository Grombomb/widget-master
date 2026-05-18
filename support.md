# Widget Master — Support

We're glad you're using Widget Master. If something's not working or you have an idea for a new widget, we want to hear about it.

## How to reach us

**Email:** [thomas.gray@luminorecruit.com](mailto:thomas.gray@luminorecruit.com)

We aim to reply within one UK working day.

## Before you email

A few of the most common questions have quick answers — give these a try first.

### A widget shows "Open Widget Master to enable Apple Health"

You haven't granted Apple Health permission yet, or it was revoked. Open the Widget Master app → **Settings** → **Permissions** → tap **Health** and follow the iOS sheet. Once granted, widgets refresh on their next timeline reload (within a few minutes), or you can pull-to-refresh in the gallery.

### A widget shows "Open Widget Master to enable Location"

Same fix, with **Location**. Tap it in **Settings** → **Permissions** and grant *While Using*. Coarse location is enough — Widget Master never asks for precise location.

### Environment widgets (UV, sunrise/sunset, humidity, pressure, golden hour, moon, daylight) won't load

Make sure Location is granted as above. If it still doesn't work after a minute, the Environment widget detail screen now shows the specific error and a **Try Again** button. Most often this is a brief WeatherKit propagation delay; tap Try Again after a few minutes.

### Health widgets show "No data yet"

Apple Health needs at least 24–48 hours of recorded data for trend widgets to render. If you've just started wearing an Apple Watch, give it a couple of days. The score and trend values are computed from your Apple Health records — Widget Master never makes up data.

### I bought Premium but a theme is locked

Tap **Settings** → **Restore Purchases**. This re-checks your StoreKit entitlement and unlocks the themes. Make sure you're signed in to the same Apple ID you used for the purchase.

### How do I share my widget data with Claude or ChatGPT?

Open the Widget Master app → **Settings** → **Share with AI**. Choose Markdown or JSON, pick which categories to include, then tap **Copy to clipboard** or **Share**. Paste into any AI chat. Nothing is uploaded automatically.

### Will my data ever leave the device?

No. Widget Master has no servers and no analytics. The only outbound calls the app makes are Apple's own WeatherKit (for environment data) and CoreLocation (for your approximate location, on demand). The full privacy policy is at [/widget-master/privacy](./privacy).

## Bug reports

When emailing a bug, please include:

1. Which widget (e.g. Sleep Score, UV Index).
2. Which size (Small / Medium / Large / Lock Screen / StandBy).
3. Your iPhone model and iOS version (Settings → General → About).
4. A screenshot of the problem if you can.

We read every email and reply to most within a working day.

## Feature requests

We want to know what's missing. Email us with the widget you wish existed — we keep a public-ish backlog and ship updates roughly every 2–4 weeks.

---

[Privacy Policy](./privacy) · [Terms of Use](./terms) · [Home](./)
