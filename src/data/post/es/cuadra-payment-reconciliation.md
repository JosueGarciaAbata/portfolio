---
publishDate: 2026-12-24T10:00:00Z
title: Cuadra — Conciliación de pagos
excerpt: Cruza ventas con movimientos bancarios. Un agente inteligente propone y una persona decide.
image: ~/assets/images/projects/cuadra.png
category: Projects
tags:
  - .NET
  - Angular
  - PostgreSQL
  - AI Agents
  - Docker
  - Security
metadata:
  title: Cuadra — Conciliación de pagos
  description: Aplicación que cruza órdenes con movimientos bancarios mediante reglas, con un agente de IA que propone mientras una persona decide. ASP.NET Core, Angular, Row Level Security de PostgreSQL, Docker, Prometheus y Grafana.
---

<div class="not-prose flex flex-wrap gap-2 my-6">
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Proyecto personal</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Datos de demostración</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">ASP.NET Core</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Angular</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">PostgreSQL</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Microsoft Agent Framework</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Docker</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Prometheus / Grafana</span>
</div>

## El problema

Una tienda vende por pasarelas, bancos y billeteras, y el dinero que llega casi nunca coincide con lo vendido:
comisiones, cobros duplicados, confirmaciones perdidas, pagos a otro nombre. Revisarlo a mano es lento.

## La solución

Cuadra compara lo que una tienda vendió con lo que realmente recibió. El equipo sube el estado de cuenta del
banco y el sistema busca a qué orden corresponde cada ingreso, por referencia, monto, fecha y nombre. Lo que no
está claro pasa a revisión, donde un agente analiza el caso y sugiere qué hacer. La decisión siempre es de una
persona.

## Cómo funciona

Primero van las reglas y después la IA. Los casos claros no llaman al modelo, así el costo es bajo y el resultado predecible.

El agente es de solo lectura. Está hecho con Microsoft Agent Framework, con límite diario de llamadas y el costo de cada una registrado.

Los datos se aíslan en la base de datos. Row Level Security de PostgreSQL separa los de cada tienda, aunque el código olvide un filtro.

La auditoría es de solo inserción. La aplicación no puede editarla ni borrarla.

## Hecho con

ASP.NET Core 10, Angular 21, PostgreSQL 17, Docker, Prometheus y Grafana, con pruebas de integración para el
aislamiento entre tiendas, los roles y las importaciones duplicadas.

## La aplicación

<div class="not-prose grid grid-cols-1 md:grid-cols-2 gap-6 my-8">
  <figure class="m-0 md:col-span-2">
    <img src="/images/projects/cuadra/agent.png" alt="Detalle de una orden con las señales del cruce, la sugerencia del agente de IA y los botones para aprobar o rechazar" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">El agente explica su sugerencia, una persona decide.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/cuadra/exceptions.png" alt="Cola de pagos pendientes con su causa y antigüedad" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Cola de revisión.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/cuadra/batch-match.png" alt="Diálogo para cruzar un depósito con varias órdenes" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Un depósito puede pagar varias órdenes.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/cuadra/metrics.png" alt="Métricas con porcentaje conciliado, excepciones abiertas por causa y costo diario del agente" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Porcentaje conciliado, casos abiertos y costo del agente, con datos de demostración.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/cuadra/audit.png" alt="Auditoría con las propuestas hechas por el agente de IA" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Auditoría.</figcaption>
  </figure>
  <figure class="m-0 md:col-span-2">
    <img src="/images/projects/cuadra/grafana.png" alt="Panel de Grafana con peticiones, latencia, llamadas y costo del agente, y memoria de la API" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Monitoreo de la API y del agente en Grafana.</figcaption>
  </figure>
</div>
