# WipeMovie

### Movie & TV Discovery and Streaming Platform

A full-stack movie and television platform designed to provide users with a modern experience for discovering movies, exploring TV series, managing their personal libraries, and accessing streaming integrations.

**Founder & Full-Stack Developer:** Tufail Anjum

<p align="center">
  <a href="https://wipemovie.vercel.app/">
    <strong>Live Project</strong>
  </a>
  &nbsp; | &nbsp;
  <a href="https://github.com/Tufaianjum12">
    <strong>Developer GitHub</strong>
  </a>
  &nbsp; | &nbsp;
  <a href="./wipemovie-android.apk">
    <strong>Download Android APK</strong>
  </a>
</p>

---

## Project Overview

WipeMovie is a full-stack application built to bring movie and TV discovery, personal media libraries, and streaming-related functionality together in one platform.

The project demonstrates practical experience in frontend engineering, backend API development, database design, third-party integrations, authentication, testing, and deployment.

## Application Screenshots

### Home and Movie Discovery

![WipeMovie Movies](assets/screenshots/wipemovie-app-movies.png)

### Movie Details

![WipeMovie Details](assets/screenshots/wipemovie-app-details.png)

### Search Experience

![WipeMovie Search](assets/screenshots/wipemovie-app-search.png)

### TV Shows

![WipeMovie TV](assets/screenshots/wipemovie-app-tv.png)

### Streaming Experience

![WipeMovie Streaming](assets/screenshots/wipemovie-app-streaming.png)

---

## Key Features

- Movie and television discovery.
- Movie and TV show detail pages.
- Search with live suggestions.
- User authentication and account management.
- Favorites, watchlists, and viewing history.
- Streaming integrations.
- Administrative dashboard and management features.
- Multi-language interface.
- Android application built with Capacitor.
- Application update and download functionality.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| UI | Tailwind CSS |
| Data fetching | TanStack Query |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Migrations | Alembic |
| Caching | Redis |
| Android | Capacitor |
| Testing | Vitest, Pytest |
| Code quality | ESLint, Ruff |
| External metadata | TMDB, TVDB, TVMaze, Wikidata |

## System Architecture

```mermaid
flowchart TD
    A[Web Application] --> B[React and TypeScript]
    G[Android Application] --> B
    B --> C[FastAPI REST API]
    C --> D[PostgreSQL Database]
    C --> E[Redis Cache]
    C --> F[External Metadata Integrations]
```

The frontend communicates with the backend through REST APIs. The backend handles application logic, database operations, caching, authentication, and external metadata integrations.

The Android application uses Capacitor to package the web application for Android devices.

## Engineering Highlights

This project demonstrates practical work in:

- Designing and developing REST APIs.
- Building a modular full-stack application.
- Relational database modeling and schema migrations.
- Authentication and access-control workflows.
- Integrating external media metadata providers.
- Implementing frontend state and data-fetching workflows.
- Writing automated backend and frontend tests.
- Building and packaging an Android application.
- Managing application configuration and deployment.

## Android Application

An Android APK is included for demonstration purposes.

**[Download WipeMovie for Android](./wipemovie-android.apk)**

The application requires a compatible Android device. Review Android installation warnings and install only if you trust the application source.

## Live Project

Explore the deployed application:

**https://wipemovie.vercel.app/**

## About the Developer

**Tufail Anjum — Founder & Full-Stack Developer**

Software Engineering student with a strong interest in backend development, scalable applications, API engineering, and AI systems.

WipeMovie represents hands-on experience in designing, developing, testing, and deploying a full-stack product.

**GitHub:** https://github.com/Tufaianjum12

---

## Portfolio Repository Notice

This repository is a public project showcase. It contains project documentation, screenshots, and a demonstration Android package. It does not provide the application's complete source code.

Copyright (c) 2026 Tufail Anjum. All rights reserved.

No permission is granted to copy, modify, redistribute, or commercially use the project materials or application without prior written permission from the copyright holder.
