# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

`met-aahack` — a project built around the Metropolitan Museum of Art's public Collection API.

**Base API URL:** `https://collectionapi.metmuseum.org/public/collection/v1`

Key endpoints:
- `GET /search?departmentId=6&hasImages=true&q=<query>` — search Asian Art (dept 6) with images
- `GET /objects/<objectID>` — fetch full details for a specific object

No API key required. The API is public and unauthenticated.
