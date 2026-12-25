---
publishDate: 2026-06-09T10:00:00Z
title: Sistema distribuido de gestión de combustible y flotas
excerpt: Una plataforma de flotas hecha con microservicios NestJS sobre gRPC que compara cuánto combustible usa realmente cada viaje con lo que debería usar.
image: ~/assets/images/projects/fuel-distributed.png
category: Projects
tags:
  - NestJS
  - gRPC
  - Microservices
  - PostgreSQL
  - Docker
  - Kubernetes
metadata:
  title: Sistema distribuido de gestión de combustible y flotas — Microservicios NestJS sobre gRPC
  description: Plataforma distribuida de gestión de flotas y combustible con microservicios NestJS que se comunican por gRPC detrás de un API gateway, con mapas de rutas, combustible estimado y real por viaje, reportes de eficiencia y despliegue en Kubernetes.
---

<div class="not-prose flex flex-wrap gap-2 my-6">
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">NestJS</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">gRPC</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Microservicios</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">API Gateway</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">PostgreSQL</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Docker</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Kubernetes</span>
</div>

## El problema

Operar una flota implica coordinar conductores, vehículos, rutas y el combustible que consume cada viaje. En
una sola aplicación grande, esa carga es difícil de escalar y un fallo puede tumbar todo, mientras la
diferencia entre el combustible esperado y el real pasa desapercibida.

## La solución

Cada responsabilidad es un servicio NestJS propio detrás de un API gateway, y los servicios se comunican
mediante contratos gRPC tipados. Cada viaje registra su consumo estimado y real con un puntaje de eficiencia,
dibujado sobre la ruta real en un mapa, así el exceso sale a la luz en lugar de esconderse en una hoja de
cálculo.

## Lo que hice

Desarrollé el módulo de rutas, con integración de mapas.

Desarrollé el módulo de viajes.

Calcula el combustible estimado frente al real y una métrica de eficiencia para cada viaje.

Implementé la comunicación gRPC entre los microservicios NestJS, detrás del API Gateway.

Construí los reportes de eficiencia de viajes y consumo de combustible.

Puse los servicios en contenedores para desplegarlos en Kubernetes.

<div class="not-prose grid grid-cols-1 md:grid-cols-2 gap-6 my-8">
  <figure class="m-0">
    <img src="/images/projects/fuel/trips-map.png" alt="Panel con un mapa de ruta y una tabla de viajes con combustible estimado y real" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Mapa de ruta y viajes con combustible estimado y real.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/fuel/route-fuel.png" alt="Resumen de ruta con totales de combustible estimado y real y eficiencia promedio" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Resumen de ruta con totales de combustible y eficiencia promedio.</figcaption>
  </figure>
</div>

## Enlaces

- **Backend:** [github.com/DavidJosueP2/Distributed-Gasoline-System](https://github.com/DavidJosueP2/Distributed-Gasoline-System)
- **Frontend:** [github.com/JoelBonillaG/Distributed-Gasoline-System-Frontend](https://github.com/JoelBonillaG/Distributed-Gasoline-System-Frontend)
