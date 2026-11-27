# 🌦️ Weather App

A simple city-based weather application built with **HTML, CSS and JavaScript**. Enter a city name to request its current weather from the OpenWeatherMap API and view the temperature in Celsius and the weather description.

<p>
  <a href="https://kanduriavinash.github.io/Weather_api/"><img src="https://img.shields.io/badge/Live%20Demo-Open%20Weather%20App-2563EB?style=for-the-badge&logo=githubpages" alt="Live demo"></a>
  <a href="https://github.com/Kanduriavinash/Weather_api"><img src="https://img.shields.io/badge/Source%20Code-GitHub-181717?style=for-the-badge&logo=github" alt="Source code"></a>
</p>

## ✨ Features

- Search current weather by city name
- Display temperature in Celsius
- Display the returned weather condition
- Handle an empty city input
- Show feedback when a city is not found or the request fails
- Toggle the dark-mode styling

## 🧰 Technology

- HTML5 — page structure
- CSS3 — layout and styling
- JavaScript — input handling, Fetch API and DOM updates
- OpenWeatherMap Current Weather API — weather data

## 🔑 API key and security

The current implementation has an OpenWeatherMap API key directly in `script.js`. **A key placed in browser JavaScript is publicly visible** to anyone who loads the site or reads the repository.

Before continuing to use this deployment, rotate the exposed key in your OpenWeatherMap account and configure a replacement with appropriate API restrictions and usage limits. Do not commit a personal key to a public repository. For a production application, place the API request behind a backend endpoint so the provider key is not shipped to browsers.

## 🚀 Run locally

1. Clone the project:

   ```bash
   git clone https://github.com/Kanduriavinash/Weather_api.git
   cd Weather_api
   ```

2. Obtain an API key from [OpenWeatherMap](https://openweathermap.org/api).
3. Configure the key for your own local test in `script.js`. Do not push your personal key to a public commit.
4. Open `index.html` in a modern browser.

## 📁 Project files

| File | Responsibility |
| --- | --- |
| `index.html` | City input, weather output and controls |
| `style.css` | Application layout and dark-mode styles |
| `script.js` | API request, response handling and theme toggle |

## 🔗 Links

- [Live weather app](https://kanduriavinash.github.io/Weather_api/)
- [OpenWeatherMap API](https://openweathermap.org/api)
- [GitHub profile](https://github.com/Kanduriavinash)

---

A small project for practising asynchronous JavaScript, HTTP requests, JSON responses, and DOM manipulation.
