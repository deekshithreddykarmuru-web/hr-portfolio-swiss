# 🇨🇭 Swiss HR Analytics Portfolio

A portfolio of interactive HR dashboards built to demonstrate data-driven HR operations, compensation analysis, and workforce analytics — aligned with Swiss labour law and market standards.

**Live demo → [yourusername.github.io/hr-portfolio-swiss](https://yourusername.github.io/hr-portfolio-swiss)**

---

## Projects

### 1. Swiss Salary Benchmarking Dashboard
**[salary-dashboard/](salary-dashboard/index.html)**

An interactive salary benchmarking tool for the Swiss Finance & Banking sector.

**Features:**
- Salary explorer — filter by role and canton, see full salary ranges (entry → director)
- Canton premium calculator — Zürich, Geneva, Zug, Basel, Vaud, Bern
- Personal salary calculator — compare your salary against market P25/P50/P75
- AHV/ALV take-home estimator (Swiss social contribution rates 2024)
- Gender pay gap checker — compliance analysis against the 5% Lohngleichheitsgesetz threshold
- Visual charts: role comparison, canton premiums, gender gap by level

**Data sources:**
- Swiss Federal Statistical Office (BFS) — Lohnstrukturerhebung LSE 2022
- [Salarium.ch](https://www.salarium.ch) — Federal salary calculator
- Michael Page Switzerland — Finance & Banking Salary Guide 2024
- Robert Half Switzerland — Salary Guide 2024

**Skills demonstrated:**
`Compensation benchmarking` `Swiss pay equity law (GlG, Lohngleichheitsgesetz)` `Data visualisation` `HR analytics`

---

### 2. Employee Attendance & Payroll Dashboard
**[attendance-payroll/](attendance-payroll/index.html)**

A full HR operations dashboard for a fictional Swiss company with 24 employees.

**Features:**
- Overview KPIs — attendance rate, payroll total, overtime, leave, risk flags
- Weekly attendance log with status tracking (Present / Absent / Leave)
- Monthly calendar heatmap (May 2024)
- Live payroll calculator — base + overtime (ArG 1.25× rate) + bonus + AHV/ALV deductions
- Full payroll register with totals
- Leave management — request tracker with approve button, balance bars
- Overtime analytics — 6-month trend by department, YTD tracking vs. 170h legal limit
- **Absenteeism AI predictor** — risk score engine (0–100) based on 6 factors with HR action tips
- Employee risk register ranked by predicted absenteeism risk

**Swiss legal compliance:**
- Overtime rate: base hourly × 1.25 per **ArG Art. 13**
- Maximum overtime: 170h/year for most employees (**ArG Art. 12**)
- Social deductions: AHV/IV/EO 6.5% + ALV 1.1% (2024 rates)

**Skills demonstrated:**
`HR operations` `Payroll calculation` `Leave management` `Workforce analytics` `Absenteeism prediction` `Swiss labour law (ArG)`

---

## Tech stack

| What | How |
|------|-----|
| Frontend | Vanilla HTML, CSS, JavaScript |
| Charts | [Chart.js 4.4](https://www.chartjs.org) |
| Fonts | DM Serif Display + DM Sans (Google Fonts) |
| Hosting | GitHub Pages |
| No build step | Open any `.html` file directly in a browser |

---

## How to run locally

```bash
git clone https://github.com/yourusername/hr-portfolio-swiss.git
cd hr-portfolio-swiss
open index.html        # macOS
# or
start index.html       # Windows
```

No npm, no build tools, no dependencies to install. Everything runs in the browser.

---

## How to deploy on GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Source: **Deploy from a branch** → `main` → `/ (root)`
4. Save → your site will be live at `https://yourusername.github.io/hr-portfolio-swiss`

---

## Project structure

```
hr-portfolio-swiss/
├── index.html                    ← Portfolio landing page
├── README.md
├── salary-dashboard/
│   └── index.html                ← Salary benchmarking tool
└── attendance-payroll/
    └── index.html                ← Attendance & payroll dashboard
```

---

## About

Built as an HR portfolio project to demonstrate practical skills relevant to the Swiss HR market, including familiarity with:
- Swiss compensation structures and BFS data sources
- Equal pay analysis methodology (Logib / Lohngleichheitsgesetz)
- Swiss labour law (ArG, AHV, ALV)
- HR data analytics and dashboard reporting

**Author:** [Your Name]  
**LinkedIn:** [linkedin.com/in/yourprofile](https://linkedin.com/in/yourprofile)  
**Role:** HR Professional | 1–3 years experience
