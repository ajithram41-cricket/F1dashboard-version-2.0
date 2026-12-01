# 🏎️ F1 Telemetry & Strategy Dashboard

🏁 A single-file Flask dashboard for exploring Formula 1 lap data. It runs analysis with pandas and numpy, renders a circuit map with matplotlib, and serves a dark-themed web interface with Chart.js charts.

📦 The whole app lives in one Python file, with the HTML, CSS, and JavaScript embedded in it.

---

## ✨ Features

- ⏱️ **Lap Pace:** compare lap times across selected drivers over the race.
- 🛞 **Tire Degradation:** scatter plot of lap time against tyre life for each stint, with a linear fit and the degradation rate in seconds per lap.
- 📊 **Pace Delta:** lap-by-lap time gap between two drivers, with a 3-lap rolling average.
- 🔧 **Pit Strategy:** a simplified model comparing your actual number of stops against 0 to 3 stops, using an assumed pit loss of 22 seconds.
- 🌡️ **Sector Heatmap:** normalized sector times for each lap, colored from fast (green) to slow (red).
- 🗺️ **Track Map:** the fastest-lap circuit outline with numbered corners, rotated to match the official orientation.
- 📡 **Live sessions:** load race, qualifying, or practice data from FastF1 by year, Grand Prix, and session type.
- 🧪 **Sample mode:** synthetic data and a synthetic circuit so the dashboard works offline.

---

## 🧰 Requirements

- 🐍 Python 3.9 or newer
- 📚 Flask, pandas, numpy, matplotlib, and fastf1

Install them with:

```bash
pip install flask pandas numpy matplotlib fastf1
```

---

## ▶️ Running

```bash
python f1_dashboard.py
```

🌐 Then open **http://127.0.0.1:5050** in your browser.

---

## 🖱️ Usage

1. 🧪 Click **Load Sample Race** to explore the dashboard with synthetic data.
2. 📡 Or click **Pull Live Session**, enter a year, Grand Prix name, and session type, then click **Pull Session**.
3. 🗂️ Use the tabs to switch between views. Each chart tab has its own driver selectors.

💾 Live sessions are cached in `_fastf1_cache/` next to the script. The first pull of a session is slow because FastF1 downloads the data. Later pulls use the cache.

---

## ⚠️ Notes and Limitations

- 🌍 **Live data needs internet access** to the F1 timing servers. If the request fails, use sample mode.
- 🛰️ **Track map requires position data.** Live loads must use `telemetry=True` for the track map to render. Loading telemetry is slower on the first pull.
- 🛑 **Pit strategy is a simplified estimate.** It ignores traffic, safety cars, tyre compound differences, and the real cost of each pit stop. Treat it as a teaching model, not a race strategy tool.
- 🧬 **Sample data is synthetic.** Its lap times and circuit shape are generated, not real.
- 🔗 **Chart.js is loaded from a CDN,** so the charts need internet access in the browser.

---

## 📁 Project Structure

```
f1_dashboard.py      # 🧠 Analysis, track map, Flask routes, and frontend
_fastf1_cache/       # 💾 Created automatically on first live load
```

---

## 🙏 Acknowledgements

- 🗺️ Track map rendering is based on the FastF1 circuit plotting example.
- 📡 Live timing data is provided by [FastF1](https://github.com/theOehrly/FastF1).
- 📈 Charts use [Chart.js](https://www.chartjs.org/).

---

🏆 *Happy racing, and may your lap times always be fast!* 🏎️💨
