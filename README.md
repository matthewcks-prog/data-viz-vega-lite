# Vega-Lite Interactive Visualizations

A collection of interactive data visualizations built with Vega-Lite, focusing on geographic, temporal, and correlation analysis.

  **Live site**: [Sun & Skin — UV vs Melanoma in Australia](https://matthewcks-prog.github.io/data-viz-vega-lite/)

## Project

### Sun & Skin — UV vs Melanoma in Australia

**Location:** `docs/`

An interactive visualization exploring the relationship between UV radiation and melanoma incidence across Australian states.

#### Features

- **Interactive Choropleth Maps**: Side-by-side comparison of UV exposure and melanoma rates by state
- **Seasonal Analysis**: Small multiples line charts showing monthly UV patterns across 8 capital cities
- **Correlation Visualization**: Scatter plot revealing the complex relationship between UV and melanoma outcomes
- **Cross-filtering**: Click states on maps to update detail cards and highlight points on scatter plot

#### Design Choices

1. **Geographic Context First**: Choropleth maps provide immediate spatial understanding, leveraging Australia's recognizable shape
2. **Color Scales**: Sequential schemes for single variables (UV: orange/red, Melanoma: blue/teal) to avoid confusion
3. **Reference Lines**: UV protection thresholds (moderate: 3, high: 6, very high: 8, extreme: 11+) provide actionable context
4. **Annotation Strategy**: Peak values marked with red dots; tooltips provide detailed values on hover
5. **Small Multiples**: Separate line charts per city enable comparison while preserving individual patterns
6. **Progressive Disclosure**: State detail cards update on interaction, reducing initial cognitive load

#### Key Insights

- **The Queensland Paradox**: Highest melanoma rates (72.7 per 100k) don't align perfectly with UV exposure, highlighting the role of behavior, genetics, and historical exposure
- **Seasonal Extremes**: All capital cities reach "extreme" UV (11+) in summer, but Darwin maintains dangerous levels year-round
- **Geographic Gradient**: Northern Territory averages 11.4 UVI annually (extreme range), while Tasmania averages 5.2 UVI
- **Actionable Context**: UV Index regularly exceeds 3 (moderate) across Australia, making daily sun protection essential nationwide

#### Data Sources

- **UV Index**: ARPANSA capital-city measurements (2022-2024), processed to monthly means. [CC BY 2.5 AU](https://data.gov.au/data/organization/australian-radiation-protection-and-nuclear-safety-agency-arpansa)
- **Melanoma Incidence**: AIHW Cancer data, Book 7 — State/territory data, 2017-2021 mean. [CC BY 4.0](https://www.aihw.gov.au/reports/cancer/cancer-data-in-australia/contents/state-and-territory)
- **Geographic Boundaries**: Natural Earth Admin-1 state boundaries (Public domain)

#### How to View

Open `docs/index.html` in a web browser. All visualizations are embedded and interactive.

**Files:**
- `index.html` - Main webpage with narrative and visualizations
- `styles.css` - Custom styling and responsive design
- `js/app.js` - Vega-Lite specifications and interaction handlers
- `specs/*.json` - Individual Vega-Lite specifications for each chart
- `data/*` - Processed datasets and geographic boundaries
- `data_wrangling_script.py` - Python script for data processing and aggregation

---

## Technical Stack

- **Vega-Lite**: Declarative visualization grammar (v5.x)
- **Vega**: Low-level rendering engine (v5.x)
- **Vega-Embed**: Embedding library (v6.x)
- **Data Processing**: Python (pandas, openpyxl) for ETL workflows
- **Geographic Data**: TopoJSON for efficient boundary encoding

## Design Philosophy

### Interactivity Principles

1. **Direct Manipulation**: Click states/regions to filter and highlight across linked views
2. **Details on Demand**: Tooltips reveal precise values without cluttering the visualization
3. **Visual Feedback**: Hover states and selection indicators provide clear interaction cues
4. **Preserve Context**: Linked views maintain awareness of selections across the entire dashboard

### Color & Encoding

- **Single-hue sequential scales** for continuous variables (avoid rainbow scales)
- **Diverging scales** only when there's a meaningful midpoint
- **Consistent encoding** across related charts (UV always warm colors, melanoma always cool colors)
- **Accessible contrast** with WCAG AA compliance for text and UI elements

### Narrative Structure

1. **What/Why/How** introduction establishes purpose and methodology
2. **Geographic exploration** leverages spatial cognition and comparison
3. **Temporal patterns** reveal seasonal behavior
4. **Correlation analysis** addresses causal questions with appropriate caveats
5. **Key takeaways** synthesize insights and provide actionable guidance

---

## License

MIT License (see LICENSE file)

**Data Licenses:**
- ARPANSA UV data: CC BY 2.5 AU
- AIHW melanoma data: CC BY 4.0
- Natural Earth boundaries: Public domain

---

## Author

Matthew Chung Kai Shing  
FIT 3179 (Monash University)  
October 2025
