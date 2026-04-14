# Institutional Modernity Without Cultural Transformation

An interactive presentation website for a graduate-level MBA course in Comparative Institutional Systems. The United Arab Emirates is used as a global case study to examine whether a state can build the institutional hardware of Western capitalism without the cultural transformation that Western institutional economics says is required.

## Research Question

Western institutional economics holds that modern capitalism requires a specific cultural substrate — impersonal trust, transparent rule of law, democratic accountability, and what Joseph Henrich calls "WEIRD psychology." The UAE challenges that assumption directly. In less than 50 years, it has constructed the institutional architecture of a modern capitalist economy — independent courts operating English common law, sovereign wealth funds with longer time horizons than any democracy, free trade zones with full foreign ownership, and a logistics hub that global commerce depends on — all without the cultural transformation that theory says is required.

**Can a state build the institutional hardware of Western capitalism without installing the cultural software? And if the hardware works without the software — what does that tell us about whether the software was ever necessary?**

## How to Run

Open `index.html` in any modern browser. No build step, no server, no dependencies to install. The only external assets are Leaflet.js, Google Fonts, and CARTO map tiles — all loaded from CDNs.

```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

## Presentation Structure

The map IS the presentation. There are no traditional slides. Two presenters navigate 13 interactive pins across the UAE in real time, clicking into location-based case studies.

### Navigation

- **Click any pin** on the map to open its case study panel
- **Arrow keys** move forward/backward through pins in presentation order
- **Escape** closes any overlay
- **Bottom navigation bar** is split between Presenter 1 and Presenter 2 for smooth handoffs
- **"Compare Global Cases"** in the header opens an overlay with 6 linked international comparisons

### The 13 Case Study Pins

| # | Pin | Category | Institutional Question |
|---|-----|----------|------------------------|
| 1 | DIFC, Dubai | Finance & Legal | Can rule of law exist without democratic accountability? |
| 2 | Abu Dhabi (ADIA/Mubadala) | Government & Capital | Does removing electoral cycles produce better long-term investment? |
| 3 | Sharjah | Education & Culture | Does institutional diversity strengthen or fragment a federation? |
| 4 | ADNOC | Energy & Resources | How was the resource curse avoided? |
| 5 | RAK Free Zone | Business & Free Zones | Is compartmentalization genuine reform or avoidance of it? |
| 6 | Expo City | Innovation & Tech | Can human capital be imported with Golden Visas? |
| 7 | Jebel Ali Port | Trade & Logistics | What is institutional trust worth in port revenue? |
| 8 | Masdar City | Innovation & Tech | Can sustainability be engineered top-down? |
| 9 | Louvre Abu Dhabi | Cultural Diplomacy | Can cultural legitimacy be purchased? |
| 10 | Dubai Internet City | Innovation & Tech | Can innovation clusters be manufactured by decree? |
| 11 | ADGM | Finance & Legal | Does internal institutional competition improve quality? |
| 12 | MBRSC / Hope Probe | Science & Space | Does scientific achievement legitimize governance models? |
| 13 | Fujairah | Strategic Infrastructure | Is authoritarian decision-making an institutional advantage? |

### Global Comparisons

Six linked international case studies accessible from every pin's "Linked Global Cases" button:

- **South Korea** — The East Asian Manufacturing Model
- **Singapore** — Authoritarian Institutions That Actually Work
- **Germany** — Ordoliberalism and Constitutional Constraints
- **Saudi Arabia** — The Parallel Attempt (Vision 2030)
- **The United States** — State Capitalism With American Characteristics
- **2008 Financial Crisis** — Institutional Buffers and Systemic Fragility

### Discussion Format

Every case study panel includes an **"Ask the Room"** section with 3 discussion questions designed to provoke debate in a graduate seminar setting. Questions connect directly to course readings (Henrich, Robinson/Acemoglu, Clark, Pistor, Ip, Beck/Seru, Krugman/Cochrane, Friedman, Fairless, The Economist).

## Technical Details

- Single self-contained `index.html` file (~68 KB)
- Leaflet.js 1.9.4 for the interactive map
- CARTO Voyager dark tiles
- Vanilla JavaScript — no frameworks, no build step
- Embedded CSS with CSS custom properties for theming
- Optimized for laptop/projector presentation; mobile-responsive fallback

## Course Context

Built for a 20–25 minute presentation in a Comparative Institutional Systems MBA course. Designed so two presenters can navigate the map live, opening case studies in real time while pausing for audience discussion at the "Ask the Room" prompts.

## License

Educational use. Source citations are embedded in each case study panel. Theoretical frameworks and data points draw from the course readings cited in the full bibliography (accessible from the Conclusion screen).
