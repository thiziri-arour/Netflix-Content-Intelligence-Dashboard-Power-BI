# Netflix Content Intelligence Dashboard — Power BI

## Overview
An end-to-end Power BI dashboard built on a Netflix/IMDB dataset of 7,000+ titles. The project covers the full analytics lifecycle: raw data ingestion, cleaning, data modeling, DAX calculations, and interactive visualization — delivering a fully interactive business intelligence solution for exploring Netflix content by rating, genre, country, and decade.

---

## Dataset
- **Source:** Kaggle — Netflix TV Shows and Movie List (IMDB-enriched)
- **Size:** ~7,000 titles
- **Fields:** Title, Type, Country, Genre, Rating, Votes, Runtime, Start Year, Image URL, Plot

---

## Tools & Skills
- **Power BI Desktop** — data modeling, DAX, visualization
- **Power Query** — data cleaning and transformation
- **DAX** — calculated columns, measures, conditional formatting
- **Azure Maps** — geographic visualization
- **GitHub** — version control and portfolio publishing

---

## Project Structure

### 1. Data Preparation (Power Query)
- Removed irrelevant columns (cast, language, summary, isAdult)
- Renamed columns to user-friendly names
- Set correct data types (rating → decimal, votes → whole number, country → geocategory, image URL → image type)
- Cleaned runtime column by replacing null values
- Filtered out non-movie/TV content (video games, shorts, nulls)
- Filtered out titles missing rating or country data

### 2. Data Modeling (DAX Calculated Columns)
- `Listing Type` — groups all type variants into "Movie" or "Television"
- `Genre` — extracts first genre from comma-separated field using `LEFT` + `SEARCH`
- `Rating Group` — buckets decimal ratings into integer groups (1–9)
- `Decade` — groups titles by release decade (80s, 90s, 2000s, 2010s, 2020s)
- `Votes Raw` — raw vote count column for accurate per-row display
- `Z Group Formatting` table — hex color gradient for dynamic conditional formatting

### 3. DAX Measures
- `# Titles` = `DISTINCTCOUNT(listings[ID])`
- `# Votes` = `SUM(listings[Votes])`
- `Avg Rating` = `AVERAGE(listings[Rating])`
- `# Movie Titles`, `# TV Titles` — filtered with `CALCULATE()`
- `Movie Avg Rating`, `TV Avg Rating` — same pattern
- `Movie Votes Label`, `TV Votes Label` — custom text combining % of total + votes per title
- `Dynamic Rating Fill` / `Dynamic Rating Font` — switch statements returning hex colors based on rating range
- `Hidden Gems` = `CALCULATE([# Titles], Rating >= 7.5, Votes < 10000)`

### 4. Dashboard Visuals (Page 1 — Rating Analytics)

| Visual | Purpose |
|---|---|
| Funnel Chart | Filter titles by rating group (1–9) |
| New Reference Card | KPIs — total titles, movies, TV shows, avg rating, votes |
| Table with Images | Browse titles with poster, plot, rating, votes |
| Movies/TV Slicer | Filter entire dashboard by content type |
| Decade Slicer | Filter by release decade — 80s through 2020s |
| Line & Stacked Column Chart | Avg rating + title count by genre |
| Country Table | Country-level stats with data bars and conditional formatting |
| Azure Map | Geographic bubble map with dynamic bubble size parameter |
| Hidden Gems KPI Card | Count of high-rated low-visibility titles |
| See Hidden Gems Button | Navigation to Hidden Gems page |

### 5. Dashboard (Page 2 — Hidden Gems)
- Full table of underrated titles — rating ≥ 7.5, votes < 10,000
- Columns: Title, Genre, Country, Rating, Votes
- Synchronized with decade slicer from main page
- Back button to return to main dashboard

---

## Key Features

### 🎨 Dynamic Conditional Formatting
All visuals share a unified color system mapping rating values to a gradient. Built using DAX switch statements returning hex color codes, applied across the funnel chart, bar chart, map bubbles, country table, and title table.

### 🗺️ Interactive Geographic Map
Azure map with bubble sizing controlled by a field parameter — users switch between Number of Titles, Average Rating, Number of Votes, and Votes per Title in real time without rebuilding the visual.

### 🗓️ Decade Filter
A styled slicer filtering the entire dashboard by release decade (80s, 90s, 2000s, 2010s, 2020s), built on a custom DAX column grouping `Start Year` into decade buckets. Synchronized across both pages so selections carry through to the Hidden Gems page.

### 💎 Hidden Gems
A custom analytical concept identifying titles with a rating ≥ 7.5 but fewer than 10,000 votes — quality content with low visibility. Surfaced as a KPI card on the main dashboard with a dedicated second page listing all qualifying titles, filterable by decade, genre, and country.

### 🖼️ Image-Embedded Table
Titles displayed with their actual poster images pulled dynamically from image URLs in the dataset, enabling visual browsing alongside ratings and vote data.

---

## Design
- **Canvas:** 1920×1080 for maximum density
- **Color palette:** Purple tones with red accent highlights for key metrics
- **Layout:** top-left = aggregate summary → bottom-right = granular detail
- **Slicers:** 4-state formatting (default, hover, press, selected)

---

## How to Run
1. Download the `.pbix` file
2. Open in **Power BI Desktop** (free from Microsoft)
3. If prompted, reconnect the data source to `netflix_list.csv`
4. Explore — all slicers and filters are interactive

---

## Key Learnings
- Full Power BI project lifecycle from raw CSV to interactive dashboard
- DAX: switch statements, CALCULATE with filters, custom text formatting measures
- Conditional formatting using calculated hex color columns
- Field parameters for dynamic measure switching
- Multi-page navigation with synchronized slicers across pages
