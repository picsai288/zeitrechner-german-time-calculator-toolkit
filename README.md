# Zeitrechner.app

Zeitrechner.app is a German-first time calculator toolkit for everyday work, planning, and timesheets.

Live site: [https://zeitrechner.app/](https://zeitrechner.app/)

## What It Does

Zeitrechner.app helps users calculate:

- Time spans between two dates or times
- Work hours with breaks
- Decimal hours
- Weekly working time
- Monthly working time
- Overtime
- Time addition and subtraction
- Days, weeks, and months between dates
- Timesheet values for Excel and CSV workflows

The site is fast, mobile-friendly, and requires no signup.

## Key Pages

- [Zeitrechner.app](https://zeitrechner.app/) - main time calculator
- [Arbeitszeitrechner](https://zeitrechner.app/arbeitszeitrechner/) - calculate work hours with breaks
- [Stundenrechner](https://zeitrechner.app/stundenrechner/) - calculate hours and minutes
- [Zeitrechner von bis](https://zeitrechner.app/zeitrechner-von-bis/) - calculate time from one point to another
- [Zeitrechner mit Pause](https://zeitrechner.app/zeitrechner-mit-pause/) - subtract breaks from time spans
- [Dezimalstunden Rechner](https://zeitrechner.app/dezimalstunden-rechner/) - convert hours and minutes to decimal hours
- [Industriezeit Rechner](https://zeitrechner.app/industriezeit-rechner/) - convert industrial time and decimal hours
- [Wochenarbeitszeit Rechner](https://zeitrechner.app/wochenarbeitszeit-rechner/) - calculate weekly working time
- [Monatsarbeitszeit Rechner](https://zeitrechner.app/monatsarbeitszeit-rechner/) - calculate monthly work hours
- [Ueberstunden Rechner](https://zeitrechner.app/ueberstunden-rechner/) - calculate overtime and plus hours
- [Feierabend Rechner](https://zeitrechner.app/feierabend-rechner/) - check work time until the end of the day
- [Stundenzettel Vorlage](https://zeitrechner.app/stundenzettel-vorlage/) - download Excel and CSV timesheet templates

## Downloads

- [Excel timesheet template](https://zeitrechner.app/assets/downloads/stundenzettel-vorlage.xlsx)
- [CSV timesheet template](https://zeitrechner.app/assets/downloads/stundenzettel-vorlage.csv)

## SEO And Indexing

- [Sitemap](https://zeitrechner.app/sitemap.xml)
- [Robots.txt](https://zeitrechner.app/robots.txt)

The sitemap covers the main calculator pages and long-tail pages for German search intent, including work-hour [calculators](https://kecalculator.com/), time-span calculators, date calculators, decimal-hour calculators, and timesheet templates.

## Tech Stack

- Static HTML
- CSS
- Vanilla JavaScript
- PWA manifest
- Service worker
- Consent-based Google Analytics 4 loading

## Local Development

Run from the project folder:

```powershell
python -m http.server 4173 --bind 127.0.0.1
```

Open:

[http://127.0.0.1:4173/](http://127.0.0.1:4173/)

To preview the deployable build:

```powershell
cd dist
python -m http.server 4174 --bind 127.0.0.1
```

Open:

[http://127.0.0.1:4174/](http://127.0.0.1:4174/)

## Notes

If the sitemap opens in a browser with the message "This XML file does not appear to have any style information associated with it", that is normal. XML sitemaps are meant for search engines and do not need visual styling.

If you see a `chrome-extension://...` script in the browser's XML view, it is usually injected by a local browser extension and is not part of the sitemap file itself.

