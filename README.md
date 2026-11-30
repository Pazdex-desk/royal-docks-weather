# Royal Albert Dock Weather Station – live conditions widget for Royal Docks Watersports

A small live panel for the Royal Docks Watersports website: wind speed, gusts and direction, air temperature and
water temperature from the weather station near the dock. New readings arrive about every 30 minutes and the panel
refreshes itself.

![Preview](preview-desktop.png)

## Add it to a page

Paste this where the panel should appear:

```html
<iframe src="https://pazdex-desk.github.io/royal-docks-weather/" title="Royal Albert Dock Weather Station" style="display:block;width:100%;max-width:640px;height:210px;border:0;" loading="lazy"></iframe>
```

- WordPress: add a **Custom HTML** block and paste the code. Other site builders: use their "Embed" / "HTML code" block.
- It fits the width it is given, phones included (up to 640 px wide). The background is transparent, so it sits on any
  section colour. It uses the site's typeface (Jost) and navy.
- Nothing is added to your page: no scripts, plugins, cookies or tracking. Everything is served from this address.
- If your site restricts embedded frames (a Content-Security-Policy), allow `https://pazdex-desk.github.io`.

## What it shows

- Wind: speed and gusts in mph, and the direction it is coming from.
- Air temperature (°C, whole degrees) and water temperature (°C).
- The time of the last reading. If no new reading arrives for 90 minutes the panel says **Paused**; if it cannot load,
  **Offline** – it never shows old numbers as live.

The readings are for information only.

The Jost typeface is © The Jost Project Authors, used under the SIL Open Font License 1.1 (`fonts/OFL.txt`).
