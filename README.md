# Training Boarding Pass

A responsive, single-file boarding pass for training exercises. Passenger, flight, seat, cabin and loyalty details are supplied through URL parameters.

**For training purposes only.** The centre code is a fixed decorative SVG and does not encode passenger or flight information. The page is not a valid boarding pass.

## Open the page

[Open on GitHub Pages](https://nevtemu.github.io/boarding-pass/)

[Open an example: Dubai to Karachi, Economy, gate A380 1, seat 49K](https://nevtemu.github.io/boarding-pass/?name=Alex%20Morgan&cabin=Y&origin=Dubai&originCode=DXB&destination=Karachi&destinationCode=KHI&departureTime=07%3A40&arrivalTime=10%3A45&flight=EK412&gate=A380%201&seat=49K&zone=D)

Example URL:

```text
https://nevtemu.github.io/boarding-pass/?name=Alex%20Morgan&cabin=Y&origin=Dubai&originCode=DXB&destination=Karachi&destinationCode=KHI&departureTime=07%3A40&arrivalTime=10%3A45&flight=EK412&gate=A380%201&seat=49K&zone=D
```

Add `?` before the first parameter and `&` between parameters. Encode spaces as `%20` and colons as `%3A`. Parameter names are case-sensitive.

## URL parameters

All parameters are optional. Except for the special cases described below, missing or empty values use the sample defaults.

| Parameter | Purpose | Default / behaviour |
| --- | --- | --- |
| `name` | Passenger name | `Ms Dalilah Gamal` |
| `cabin` | Cabin code: `Y`, `W`, `J` or `F` | `Y`; invalid codes also use `Y` |
| `origin` | Departure city | `Dubai` |
| `originCode` | Departure airport code | `DXB` |
| `destination` | Arrival city | `Sydney` |
| `destinationCode` | Arrival airport code | `SYD` |
| `departureTime` | Departure time, in 24-hour format | `08:05`; accepts `H:mm` or `HH:mm`; invalid times use `08:05` |
| `arrivalTime` | Arrival time | `15:25`; displayed as supplied |
| `flight` | Flight number | `EK412` |
| `sequence` | Sequence number | `027`; include leading zeros when needed |
| `gate` | Gate or CST identifier | `A380YC`; for example, `A380%201` displays `A380 1` |
| `seat` | Seat number | `55H` |
| `zone` | Boarding zone | `D` |
| `tag` | Text beside the page title | Hidden when missing, empty or whitespace-only, including the parentheses |
| `skywards` | Emirates Skywards tier | Hidden when missing, empty or invalid |
| `quantas` | Frequent flyer tier on a separate line | Hidden when missing, empty or invalid |

City names and airport codes are separate inputs. Change both when changing the route.
Omit the loyalty parameters to hide both lines. Omit `tag`, or use `tag=`, to hide the tag.

## Dates and calculated times

Both flight dates show **today in Dubai time (`Asia/Dubai`)**, calculated once when the page loads. There is no update timer. Reload the page to refresh the date after midnight.

The departure time determines the three milestone times:

| Milestone | Calculation | Example for departure at 07:40 |
| --- | --- | --- |
| Check-in | Departure minus 3 hours | `04:40` |
| Clear security | Departure minus 1 hour | `06:40` |
| Boarding | Departure minus 45 minutes | `06:55` |

Times wrap correctly across midnight. A tooltip and accessible label identify milestones that fall on the previous day. Arrival time is an independent input and is not calculated from departure.

`departureDate`, `arrivalDate`, `checkIn`, `security` and `boarding` are not URL parameters. Supplying them does not override the calculated values.

## Files

Publish the current boarding pass HTML as `index.html`. The page includes its CSS, JavaScript, decorative code and outlined white Emirates logo. It requires no separate font file or build step. The HTML also works locally in a browser.

URL values are displayed as text. Use fictional passenger details in training links: names and other parameters are visible in the URL and can remain in browser history or shared messages.
