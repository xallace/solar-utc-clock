# Helios & Chronos · Solar & UTC clocks

Two percentage clocks share one local-day timeline. **Helios** measures daylight remaining between sunrise and sunset. **Chronos** measures how much of the UTC day has elapsed. Both refer to the same moment.

![Daylight and UTC instruments](Helios-Chronos.png)

## Open locally

Open `index.html` in a modern browser and keep `solar-model.js` beside it. The dials, styling, icons and calculations run locally, without a CDN or build step. Browser geolocation is optional and can require HTTPS or localhost.

## Use the clocks

- **Select a dial** or use **Readings** to inspect the underlying solar or UTC values. The drawer never resets the selected time.
- **Drag the timeline** to preview the selected local day. The warm segment marks daylight. Arrow keys move by 30 seconds and Page Up/Down by one hour. Select Sunrise, Solar noon or Sunset to jump to an event.
- **Play day** replays a full local day in 30 seconds from live mode, or resumes at the selected preview time. Pause holds the chosen instant. **Go live** returns to the device clock.
- **Choose a calendar date** to compare seasons. For example, select Reykjavík in June and inspect the short interval of sunlight after midnight.
- **Display** controls precision (one to four decimals), dial markings and reduced motion. **F** toggles focus mode. **Escape** closes the active panel first.
- **Night mode:** the remaining daylight stays at zero. The lunar arc and battery show overnight progress from sunset to the next sunrise. During polar day or polar night the meter holds at 100% or 0% and no fictitious event time is shown.

## Location and time

The default is Göppingen, Germany. Other presets are London, New York, Tokyo, Sydney, Reykjavík and Singapore. Their time zones follow the browser’s IANA rules. Changing location in preview preserves the UTC instant. Day boundaries are resolved separately so local daylight-saving changes can produce a 23- or 25-hour timeline.

Manual latitude and longitude are signed decimal degrees. Select the desired time zone explicitly; coordinates alone do not determine civil time. **Use my location** requests browser permission only on demand and uses the device time zone. The page does not upload or persist coordinates.

## Solar model and limits

The model uses the NOAA-style fractional-year approximation to estimate apparent sunrise, meridian transit and sunset. The calendar day is counted without local time-zone offset changes. Neighbouring dates are calculated independently for overnight progress. The precision setting affects only formatting, not the accuracy of the astronomical estimate. Local topography and atmospheric conditions can change observed times.

### 1. Fractional Year Angle ($\gamma$)
Given the day of the year $N \in [1, 366]$:
$$\gamma = \frac{2\pi}{365} (N - 1)$$

### 2. Equation of Time ($E_t$ in minutes)
Accounts for orbital eccentricity and axial tilt:
$$E_t = 229.18 \cdot \left(0.000075 + 0.001868\cos\gamma - 0.032077\sin\gamma - 0.014615\cos 2\gamma - 0.040849\sin 2\gamma\right)$$

### 3. Solar Declination ($\delta$)
$$\delta = 0.006918 - 0.399912\cos\gamma + 0.070257\sin\gamma - 0.006758\cos 2\gamma + 0.000907\sin 2\gamma - 0.002697\cos 3\gamma + 0.00148\sin 3\gamma$$

### 4. Hour Angle ($H_0$) at Sunrise & Sunset
Using official atmospheric refraction zenith angle $\theta_0 = 90.833^\circ$:
$$\cos H_0 = \frac{\cos(90.833^\circ) - \sin\phi\sin\delta}{\cos\phi\cos\delta}$$

Where $\phi$ is observer latitude.

### 5. Solar Daylight Battery Metric
During daylight ($T_{\text{rise}} \le t \le T_{\text{set}}$):
$$\mathcal{B}_{\text{left}}(t) = \frac{T_{\text{set}} - t}{T_{\text{set}} - T_{\text{rise}}} \times 100\%$$

During nighttime ($t > T_{\text{set}}$ or $t < T_{\text{rise}}$), $\mathcal{B}_{\text{left}}(t) = 0\%$ and the nocturnal recharge bar tracks:
$$\mathcal{R}_{\text{night}}(t) = \frac{t - T_{\text{set}}}{T_{\text{rise, next}} - T_{\text{set}}} \times 100\%$$

---

## Verification

Run `node tests/verify.mjs` with Node.js. The tests cover seasons, polar conditions, thresholds, calendar dates, overnight continuity, UTC midnight and percentage formatting.

## License

Distributed under the [MIT License](LICENSE). Copyright © 2026 Walter (@xallace).
