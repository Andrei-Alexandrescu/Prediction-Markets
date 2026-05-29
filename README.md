# Prediction Markets vs Traditional Econometrics

A premium, interactive single-page website exploring prediction markets and their comparison with traditional econometric forecasting methods.

## Features

### Content
- **Hero Section** — animated market ticker, orb backgrounds, live-counting statistics
- **What Are Prediction Markets?** — 4 core concepts, real platform examples, interactive timeline, information flow diagram
- **Traditional Econometrics** — 6 model types with stylized equations (OLS, VAR, Bayesian, DSGE, ML, ARIMA)
- **Side-by-Side Comparison** — 5 dimensions compared with visual scoring + dual radar charts
- **Interactive Simulator** — adjustable sliders (base probability, liquidity, model confidence, shock size) + 5 economic shock scenarios
- **Case Studies** — 5 tabbed case studies (Elections, Inflation, Recession, COVID-19, Fed Policy) each with a chart
- **Critiques & Limitations** — 6 critiques for each approach, academically balanced
- **Research & References** — 9 clickable academic papers + citation growth chart

### UX Features
- 🌙 Dark / ☀️ Light mode toggle
- 🔍 Search modal (⌘K) with keyboard navigation
- 📖 Glossary panel with 12 economic terms
- 📊 9 interactive charts (Chart.js)
- 📜 Scroll progress bar
- ✨ Reveal-on-scroll animations
- 📈 Animated counter statistics
- 🎚️ Live sliders with economic shock buttons
- 📱 Fully responsive (mobile-first)

### Design
- **Fonts**: Syne (headings) + Newsreader (body) + DM Mono (code/data)
- **Aesthetic**: Dark-first, Bloomberg/Stripe-inspired, cinematic
- **Colors**: Accent blue (#4f9ef8), purple (#7c5cfa), teal (#2dd4bf), orange (#f97316)
- **Glassmorphism** on search modal and nav
- **Animated gradient orbs** in hero background
- **Grid texture** with radial fade

## How to Run

### Option 1: Direct open
Simply open `index.html` in any modern browser. No server required.

### Option 2: Local server (recommended for best performance)
```bash
# Python
python3 -m http.server 8080

# Node.js
npx serve .

# VS Code
# Use the Live Server extension
```

Then visit `http://localhost:8080`

## Dependencies (CDN — no installation needed)
- **Chart.js 4.4.1** — all charts and visualizations
- **Google Fonts** — Syne, DM Mono, Newsreader

## Browser Support
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Accessibility
- ARIA labels on all interactive elements
- Role attributes on landmarks and lists
- Keyboard navigation (Tab, Enter, Escape, ⌘K)
- Screen-reader fallback text on all canvas charts
- Focus indicators on all interactive elements
- Sufficient color contrast ratios

## Academic Sources
1. Hayek, F.A. (1945). *The Use of Knowledge in Society*. AER.
2. Wolfers, J. & Zitzewitz, E. (2004). *Prediction Markets*. JEP.
3. Arrow, K. et al. (2008). *The Promise of Prediction Markets*. Science.
4. Hanson, R. (2004). *Combinatorial Information Market Design*. ISF.
5. Berg, Nelson & Rietz (2008). *Results from a Dozen Years of Election Futures Markets*. AER.
6. Tetlock, P. (2005). *Expert Political Judgment*. Princeton UP.
7. Cowgill & Zitzewitz (2015). *Corporate Prediction Markets*. RES.
8. Manski, C.F. (2006). *Interpreting the Predictions of Prediction Markets*. Economics Letters.
9. Dreber et al. (2015). *Using Prediction Markets to Estimate Replication*. PNAS.
