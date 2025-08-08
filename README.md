# Dashboard-app
# 🌐 Weather Polygon Dashboard

An interactive React + Next.js dashboard to draw custom polygons on a Leaflet map, fetch weather data from the **Open-Meteo API**, and color regions based on temperature thresholds. Built with **TypeScript**, **Zustand**, **Tailwind CSS**, and **react-leaflet-draw**.

## 🚀 Features

- 🗺️ Draw, edit, and delete polygons directly on the map.
- ⏱️ Use a timeline slider (single & range mode) to view hourly weather data across 30 days.
- 🌡️ Fetch real-time temperature (or any other Open-Meteo field) using polygon coordinates.
- 🎨 Color each polygon based on custom threshold rules (e.g. <10°C = red).
- 🧠 Local state management with Zustand.
- ⚡ Fast, responsive, and mobile-friendly design.

---

## 📸 Demo

![Dashboard Screenshot](./screenshot.png) <!-- Replace with your actual image path -->

---

## 🧱 Tech Stack

- **Frontend**: React, Next.js (App Router), TypeScript, Tailwind CSS
- **Mapping**: Leaflet, React-Leaflet, React-Leaflet-Draw
- **State Management**: Zustand
- **Weather API**: [Open-Meteo API](https://open-meteo.com/)

---

## 📦 Installation

```bash
git clone https://github.com/your-username/weather-polygon-dashboard.git
cd weather-polygon-dashboard
npm install --legacy-peer-deps
npm run dev
