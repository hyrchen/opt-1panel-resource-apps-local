## Introduction

**VPSMeoW** is a self-hosted dashboard for VPS restocks and articles. It collects restock sites, NodeSeek posts and blogger articles in one place, pushes the matches you care about to MeoW, and generates scheduled digests with AI. On first visit, create the admin account with the setup token printed in the container startup log; all settings live in the SQLite database in the persistent data directory.

## Features

- **Restock Monitoring**: Talks to StockPing and pushes restocks, sold-outs and new plans per merchant or per plan, with cooldown and expiry filtering.
- **Article Rules**: Covers NodeSeek, the MeowVPS blog and foreign VPS reviews with keywords, keyword groups, regexes, authors, categories and block keywords, and decides per rule whether to push each match.
- **AI Digests**: Sends matched articles and restock events to an OpenAI-compatible endpoint on a schedule, retrying failed runs automatically.
- **Realtime Dashboard**: Overview, articles, restocks and digests pages update over SSE, adapt to phone, tablet and desktop, and support light and dark themes.
- **Health Alerts**: Reports per-source status at startup and on a schedule, alerts when a source keeps failing, and notifies when it recovers.
