# Design Thinking & BMI in Automotive: people first, then AI and IoT

![Type](https://img.shields.io/badge/type-Seminar%20paper-B5432C) ![Method](https://img.shields.io/badge/method-Literature%20%2B%20case%20analysis-8A6300) ![Year](https://img.shields.io/badge/year-2026-7A6B60)

What happens to a car maker's business model when machines start to talk and predict? This seminar paper looks at German automotive firms and argues that AI and IoT open up new service-based business models, but only pay off when people, skills and culture move with them. Design Thinking & Business Model Innovation module (M.Sc. Industry 4.0 & Management, FOM, 2026).

## Problem
Industry 4.0 started in Germany, and the automotive sector, one of the country's economic pillars, has adopted it widely. AI and IoT already improve production, quality and maintenance. The harder question is how they change the way firms create, deliver and capture value, and why technology alone often fails: skills gaps, worry about automation and rigid hierarchies can turn a digital investment into resistance.

## Approach
```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#B5432C','primaryTextColor':'#FFFFFF','primaryBorderColor':'#B5432C','lineColor':'#8C8279','fontFamily':'Helvetica Neue, Arial, sans-serif'}}}%%
flowchart LR
    A{{"3 research<br/>questions"}} --> B{{"Literature<br/>Scopus, Web of<br/>Science, Scholar"}}
    A --> C{{"Case material<br/>German<br/>automotive"}}
    B --> D{{"Recurring<br/>themes"}}
    C --> D
    D --> E{{"4 case areas"}}
    E --> F{{"Benefits and<br/>challenges"}}
    style A fill:#B5432C,color:#FFFFFF,stroke:#B5432C
    style B fill:#8A6300,color:#FFFFFF,stroke:#8A6300
    style C fill:#8A6300,color:#FFFFFF,stroke:#8A6300
    style D fill:#7A6B60,color:#FFFFFF,stroke:#7A6B60
    style E fill:#7A6B60,color:#FFFFFF,stroke:#7A6B60
    style F fill:#B5432C,color:#FFFFFF,stroke:#B5432C
```
Qualitative study: a literature review of peer-reviewed work on Industry 4.0, AI, IoT, business model innovation and human-centred design, compared with documented German automotive cases (company reports, industry analyses, public strategy documents). The four case areas are digital factories, predictive maintenance, supply-chain collaboration and human-machine collaboration.

## Key findings
![Business model canvas board. Gold notes show what the paper finds: partners share data platforms, AI analytics and reskilling as key activities, data and skilled people as key resources, service offers such as predictive maintenance and digital product-service systems, continuous service relationships and recurring service revenue. Grey-brown notes mark channels, customer segments and cost structure, which the paper does not cover.](docs/figures/canvas-board.svg)

The canvas is my own mapping of the paper's findings onto the nine business model canvas blocks. Gold notes come from the paper; grey-brown notes show what it leaves open.

- **AI and IoT shift the value proposition from product to service.** Predictive maintenance, remote monitoring and digital product-service systems move automotive firms from one-time sales toward recurring, outcome-based offers.
- **The model is an ecosystem, not a factory.** Shared data platforms and knowledge sharing between OEMs and suppliers are what make these services work.
- **People decide whether it lasts.** Human-centred design, reskilling and participation turn the technology into results; without them, skills gaps, hierarchies and poor human-technology fit block the change. The paper calls this a socio-technical transformation.

![Findings board. Benefits: new service-based revenue models, less downtime and better resource use, collaborative supply chains, worker engagement and skills. Challenges: skills gaps, hierarchies that slow agile change, change that must fit the culture, human-technology fit.](docs/figures/findings-board.svg)

## What this is / is not
- **Is:** a short qualitative seminar paper that combines a literature review with secondary case material on German automotive firms, using human-centred design as the lens on business model innovation.
- **Is not:** a design-thinking workshop or a field study. There are no interviews, user tests or company data, no single company is analysed in depth, and no numbers are measured. The business model canvas is my mapping of the findings, not a canvas from a company.
- The full paper is not published here. This repo holds a summary and redrawn figures only.

## Tools and methods
- Literature review: Scopus, Web of Science, Google Scholar; peer-reviewed, recent work first
- Secondary case analysis: company reports, industry analyses, press releases, public strategy documents
- Business model canvas (for this summary) and thematic synthesis
- Diagrams: Mermaid and hand-written SVG

## My role
Sole author: research questions, source selection, case analysis and the written paper. The canvas and the findings board were made for this repo.

## Repo map
```
.
├── README.md
├── LICENSE
├── .gitignore
└── docs/
    └── figures/
        ├── canvas-board.svg
        └── findings-board.svg
```

## Sources
Key papers cited in the seminar paper:
1. Duarte, N., & Dong, R. K. (2026). Industry 4.0 technologies as drivers of strategic and business model innovation: A conceptual framework. *Systems*, 14(1), 4.
2. Nguyen Ngoc, H., Lasa, G., & Iriarte, I. (2022). Human-centered design in Industry 4.0: Case study review and opportunities for future research. *Journal of Intelligent Manufacturing*, 33(1), 35–76.
3. Ligarski, M. J., Rożałowska, B., & Kalinowski, K. (2021). A study of the human factor in Industry 4.0 based on the automotive industry. *Energies*, 14(20), 6833.
4. Eslami, M. H., Achtenhagen, L., Bertsch, C. T., & Lehmann, A. (2023). Knowledge-sharing across supply chain actors in adopting Industry 4.0 technologies: An exploratory case study within the automotive industry. *Technological Forecasting and Social Change*, 186, 122118.
5. Bretz, L., Klinkner, F., Kandler, M., Shun, Y., & Lanza, G. (2022). The ECO maturity model: A human-centered Industry 4.0 maturity model. *Procedia CIRP*, 106, 90–95.

Seminar paper: *Human Centered Business Model Innovation Using AI and IoT in Industry 4.0: The German Automotive Case*. FOM Hochschule, Essen, 2026.

## Licence
Code: MIT. Documents and figures: CC BY 4.0. See [LICENSE](LICENSE).
