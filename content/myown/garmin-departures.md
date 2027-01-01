---
date: "2026-03-23"
title: Garmin odjezdy Brno
summary:
  Aplikace pro hodinky Garmin, která najde nejbližší zastávky a zobrazí odjezdy spojů IDS JMK.
  Poloha uživatele neopouští hodinky.
tags: ["Garmin", "Monkey C", "GTFS"]
cover:
  image: /myown/images/garmin_departures1.avif
---

Aplikace pro hodinky Garmin s dotykovým displejem, která pomocí GPS najde nejbližší zastávky a zobrazí odjezdy spojů Integrovaného dopravního systému Jihomoravského kraje (IDS JMK). Má první vibe-coded aplikace.

Databáze zastávek je uložená přímo v hodinkách, poloha uživatele zařízení neopouští a šetří se i přenesená data.
Data z jízdních řádů ve formátu GTFS předem zpracovává skript v Pythonu do úsporného formátu.
Zastávky jsou seřazené podle zeměpisné šířky a nejbližší z nich se hledají binárním vyhledáváním.

Odjezdy zahrnují zpoždění. V případě výpadku dat se používá [Transitland](https://www.transit.land/).

![Odjezdy z nejbližších zastávek](/myown/images/garmin_departures1.avif)
![Výběr zastávky](/myown/images/garmin_departures2.avif)

- [Garmin Connect IQ Store](https://apps.garmin.com/apps/c7b71ea3-1e93-4849-b6c8-4928d8a731d0)
- [GitHub](https://github.com/kudlav/garmin-departures-brno)
