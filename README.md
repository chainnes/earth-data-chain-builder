# Earth-Data Chain Builder

> **Status: Concept.** This project is listed as a concept on [charlenecordero.com/portfolio](https://charlenecordero.com/portfolio). It has not been built or deployed yet. This repository currently holds the project plan and documentation only, with no application code.

## Overview

Earth-Data Chain Builder lets a user pick a location, then link live weather, sunlight, air quality, and terrain data into an animated map card.

Earth data is spread across many sources. The builder is meant to chain those layers for one place into a single, easy-to-read animated card.

- **Category:** GIS & Remote Sensing
- **Portfolio status:** Concept
- **Live demo:** None yet

## Planned features

- Pick a location on a map or by search
- Link live weather, sunlight, air quality, and terrain layers
- An animated map card that shows the chained layers

## Planned architecture

```mermaid
flowchart LR
  A[Pick a location] --> B[Link earth-data layers]
  B --> C[Animated map card]
```

## Planned tech stack

- Weather
- Air quality
- Terrain
- Maps

These are planning choices taken from the portfolio tags and may change during the build.

## Setup and run

There is nothing to install or run yet, because no code has been written. Setup steps will be added here when the first prototype lands.

## Usage

Not available yet. The intended flow is: Pick a location → Link earth-data layers → Animated map card.

## Project structure

```
earth-data-chain-builder/
└── README.md    project plan (concept stage)
```

## Roadmap

1. Choose public data sources for weather, sunlight, air quality, and terrain
2. Build location picking on a map
3. Chain the layers into one card
4. Add animation
5. Publish a demo

## License

No license file is included yet. Until one is added, all rights are reserved by the author. Ask before reusing the code or content.

## Author

Charlene Cordero — [charlenecordero.com](https://charlenecordero.com) · [Portfolio](https://charlenecordero.com/portfolio) · GitHub [@chainnes](https://github.com/chainnes)
