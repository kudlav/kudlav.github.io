---
date: "2024-12-29"
title: Mokry nosek
summary:
  E-ink displej, který na jednom místě ukazuje počasí, meníčka, odjezdy MHD, sdílená kola, události i aktuální teplotu
  s vlhkostí.
tags: ["ESP32", "PlatformIO", "C++", "TypeScript", "Node.js", "GTFS"]
cover:
  image: /myown/images/mokrynosek1.avif
---

Domácí informační displej s e-ink panelem. Na jednom místě ukazuje předpověď počasí, přes den odjezdy MHD a sdílená kola, přes poledne meníčka nejbližších restaurací a v noci úspornou variantu s kalendářem a připomínkami.
Namísto 3D tisku je displej umístěn do dřevěného rámečku IKEA [RÖDALM](https://www.ikea.com/cz/cs/p/roedalm-ram-cerna-10548867/).

![Kočka prohlížející si displej s odjezdy MHD](/myown/images/mokrynosek2.avif)
![Displej s předpovědí počasí, kalendářem a připomínkou](/myown/images/mokrynosek1.avif)

## Firmware

Displej řídí deska ESPink s čipem ESP32, teplotu a vlhkost měří senzor SHT45.
Zařízení se probudí, odešle naměřené hodnoty přes HTTPS na server a stáhne hotový obrázek ve formátu PNG.
Displej překreslí jen tehdy, když se obrázek změnil, a poté se znovu uspí.

- [GitHub](https://github.com/kudlav/mokrynosek-esp)

## Server

Server v TypeScriptu (Node.js, Express) sbírá data z jednotlivých zdrojů a skládá z nich výsledný obrázek.
Jízdní řády ve formátu GTFS importuje do databáze SQLite.
Rozvržení obrazovky se během dne mění a webová administrace ve Vue umožňuje zobrazit na displeji vlastní oznámení nebo odpočet.

Zdrojový kód serveru (zatím) není veřejný.
