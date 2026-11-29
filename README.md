# Mini Google 1998 — AI Lab Search Engine

A standalone, offline search engine demonstration built for 1st-year AI lab coursework. It compares early pre-1998 term-frequency search engine ranking (easily manipulated via keyword stuffing) against Google's revolutionary **Random Surfer PageRank algorithm** combined with anti-spam signals (user dwell time, bad reports, and keyword repetition penalties).

## Features
- **100% Standalone & Offline**: Single-file implementation (`index.html`) using pure HTML5, vintage 1998 CSS, and vanilla JavaScript. No external libraries, CDNs, or server requirements.
- **Authentic 1998 Google Aesthetic**: Vintage multi-color Catull logo, retro beveled input buttons, and authentic 1998 search results display.
- **Two Comparative Ranking Engines**:
  - **Ranking 1 (Old Fashion)**: Raw keyword density (Title matches $\times 3$ + Content matches). Shows how spam pages with 50+ repetitions easily manipulate ranking.
  - **Ranking 2 (New Fashion)**: PageRank with Random Surfer model ($d=0.85$), logarithmic term dampening, dwell time/user retention scaling, bad report penalties, and spam word triggers.
- **Interactive Stochastic Random Surfer Simulator**: Live 500-step random walk animation across the embedded web graph comparing Monte Carlo empirical visit frequencies with theoretical PageRank.
- **4 Lab Scenario Presets**: Quick-test queries highlighting academic vs. spam, replica watch keyword stuffing, high dwell time documentation, and phishing flags.

## How to Run
Simply double-click `index.html` to open it in any web browser, or run a local static server:
```bash
python3 -m http.server 8080
```
Then navigate to `http://localhost:8080`.
