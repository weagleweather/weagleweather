# Weagle Weather

South Florida weather site. Plain static files: no build step.

- `index.html` – the page
- `data.json` – 7-day forecast, forecast discussion and radar time
- `radar.mp4`, `radar.jpg` – radar loop from AguaceroWx and its poster frame
- `7day.png` – 7-day board graphic from AguaceroWx

To update the forecast, edit `data.json` and commit. To update the radar, replace `radar.mp4` and `radar.jpg` and change `radar.recorded` in `data.json`.
