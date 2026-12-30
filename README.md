# Moon tilt explorer

An interactive tool showing why the Moon's lit side can seem not to point at the Sun (the "Moon tilt illusion"), and why it does.

Live: https://funwithscience.net/moon-tilt/

Set a date, time and place, then compare:

- **Flat panorama view** – the sky laid out as a map (compass across, height up). The great-circle arc from the Moon to the Sun bends.
- **Taut-string view** – the sky as a stretched string or a straight-lens camera shows it. The same arc is a straight line and the lit side aims along it.
- **Horizon view from outside** – the observer's lines of sight to the Sun and Moon, with sunlight reaching the Moon parallel to the observer's own line to the Sun.
- **Earth and Moon from space** – with a switch between enlarged and true scale, an "Add the Sun" perspective view from just above the plane of Earth's orbit, and an option to mark the same two angles here and in the horizon view. A link ending in `#hey-name` puts that name on the sign over the scale switch.

- **The same moment on a flat map** – the Sun and Moon placed over their real overhead points on the north-pole-centred map at adjustable heights, with the angle between where that geometry puts each body and where it is in the sky, charted through the day, plus the lit fraction it would give from other places.

The page also embeds fromjesse's filmed outdoor string test (YouTube, from 6:40).

## How it works

Sun and Moon positions are calculated in the browser by [Astronomy Engine](https://github.com/cosinekitty/astronomy) (Don Cross, MIT licence) for the chosen place on Earth's surface. Atmospheric refraction is left out, so heights very close to the horizon can differ from what is seen by up to about half a degree.

The page is a single file, `docs/index.html`, served by GitHub Pages.

## Checking the numbers

`moonTilt.geometry(utcMilliseconds, latitude, longitude)` is exposed in the browser console and returns every figure the page draws.

Checked against Skyfield with the JPL DE421 ephemeris at 400 random moments between 2000 and 2050, at latitudes from 80° S to 80° N:

| Quantity | Largest difference |
| --- | --- |
| Sun and Moon height and compass direction | 0.009° |
| Direction the lit side points (α) | 0.015° |
| Straight-line guess (β) | 0.016° |
| Moon distance | 54 km |
| Overhead (sub-solar, sub-lunar) points | 0.009° |
| Flat-map error angles (300 moments, independent calculation) | 0.012° |

α, β and the gap δ = α − β follow Myers-Beaghton & Myers, "The Moon Tilt Illusion", KoG 18 (2014), equations 3, 12 and 13. Atmospheric refraction is left out.

## See also

The [Moon phases simulation at scisim.org](https://scisim.org/sims/earth-space/moon_phases) is a good general introduction to why the Moon has phases, and was the starting point for this page.
