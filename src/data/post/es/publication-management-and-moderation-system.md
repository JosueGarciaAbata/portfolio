---
publishDate: 2026-06-08T10:00:00Z
title: Sistema de gestión y moderación de publicaciones
excerpt: Un marketplace donde los usuarios encuentran productos cercanos y un equipo de moderación mantiene confiable el catálogo, respaldado por un pipeline de calidad en Jenkins.
image: ~/assets/images/projects/marketplace.png
category: Projects
tags:
  - Java
  - Spring Boot
  - React
  - PostgreSQL
  - PostGIS
  - Jenkins
metadata:
  title: Sistema de gestión y moderación de publicaciones — Marketplace con PostGIS y Jenkins
  description: Marketplace en Spring Boot y React con búsqueda de productos por ubicación usando PostGIS, seguridad JWT, un flujo de moderación de incidencias y apelaciones con notificaciones por correo, y un pipeline de calidad en Jenkins con SonarQube, JaCoCo, JMeter y Playwright.
---

<div class="not-prose flex flex-wrap gap-2 my-6">
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Spring Boot</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">React</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">PostgreSQL</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">PostGIS</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Autenticación JWT</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Jenkins</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">SonarQube</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">JMeter</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Playwright</span>
</div>

## El problema

Un marketplace abierto vive de la confianza y la relevancia. Los compradores quieren lo que de verdad está
cerca, y alguien tiene que frenar las estafas y las malas publicaciones antes de que se extiendan por el
catálogo.

## La solución

Una API en Spring Boot y una interfaz en React. Cada publicación tiene una ubicación real, así el catálogo
puede filtrar productos por distancia con consultas espaciales. Un flujo de moderación permite que los
usuarios reporten incidencias y los vendedores apelen las decisiones, y un pipeline de CI revisa la calidad de
cada cambio.

## Lo que hice

Desarrollé el módulo de moderación de incidencias y apelaciones, en el backend y el frontend.

Añadí su lógica de negocio y las notificaciones por correo.

Implementé la búsqueda de productos por cercanía con consultas espaciales de PostGIS.

Protegí la plataforma con JWT.

Construí el pipeline de calidad de CI en Jenkins.

Ejecuta análisis de SonarQube, cobertura con JaCoCo, pruebas de carga con JMeter y pruebas de extremo a
extremo con Playwright.

<div class="not-prose grid grid-cols-1 md:grid-cols-2 gap-6 my-8">
  <figure class="m-0">
    <img src="/images/projects/marketplace/catalog.png" alt="Catálogo de productos con filtros de categoría, precio y distancia" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Catálogo con filtros de categoría, precio y distancia.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/marketplace/moderation-dashboard.png" alt="Panel de moderación con el seguimiento de las incidencias reportadas" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Panel de moderación de las incidencias reportadas.</figcaption>
  </figure>
</div>

## Enlaces

- **Backend:** [github.com/DavidJosueP2/Marketplace_Link](https://github.com/DavidJosueP2/Marketplace_Link)
- **Frontend:** [github.com/DavidJosueP2/Marketplace-Link-Front](https://github.com/DavidJosueP2/Marketplace-Link-Front)
