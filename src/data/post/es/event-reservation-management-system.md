---
publishDate: 2026-06-03T10:00:00Z
title: Sistema de reservas para eventos
excerpt: Un backend de venta de entradas para eventos de alta demanda, donde 1.000 personas compiten por el mismo asiento y gana exactamente una.
image: ~/assets/images/projects/events.svg
category: Projects
tags:
  - Java
  - Spring Boot
  - PostgreSQL
  - Redis
  - Stripe
  - Gatling
metadata:
  title: Sistema de reservas para eventos — Control de concurrencia con Spring Boot y Redis
  description: Backend de reserva de entradas con Java 21, Spring Boot 3, PostgreSQL y Redis. Un bloqueo distribuido fuera de la transacción evita reservas duplicadas bajo concurrencia extrema, validado con pruebas de carga en Gatling.
---

<div class="not-prose flex flex-wrap gap-2 my-6">
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Control de concurrencia</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Java 21</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Spring Boot 3</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">PostgreSQL</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Redis</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Stripe</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Gatling</span>
</div>

## El problema

Cuando muchas personas intentan reservar el mismo asiento a la vez, un sistema de entradas puede crear
reservas dobles y datos inconsistentes. El caso de prueba fue el peor: 1.000 usuarios por el mismo asiento,
donde debe ganar exactamente uno y los otros 999 deben recibir un conflicto claro.

## La solución

Un bloqueo en Redis retiene el asiento mientras el comprador paga, las restricciones de integridad de
PostgreSQL actúan como última defensa y Stripe Checkout procesa el pago.

## Lo que hice

Construí todo el backend con Java 21, Spring Boot 3 y PostgreSQL.

Implementé el bloqueo en Redis para la disputa por los asientos.

Al principio todo el flujo de reserva corría dentro de una transacción de base de datos, así que hasta los
usuarios que iban a perder abrían una.

Moví el bloqueo fuera de la transacción, así 999 peticiones se rechazan antes de tocar la base de datos y solo
la ganadora abre una.

Al final no fue solo Redis, fue el alcance de la transacción.

<div class="not-prose grid grid-cols-1 md:grid-cols-2 gap-4 my-8">
  <div class="rounded-xl bg-gray-50 dark:bg-slate-800 ring-1 ring-gray-200 dark:ring-slate-700 p-4">
    <div class="text-2xl font-bold text-blue-700 dark:text-blue-300 leading-tight break-words">−67%</div>
    <div class="text-sm font-medium mt-1 dark:text-slate-200">Latencia mediana</div>
    <div class="text-xs text-gray-500 dark:text-slate-400 mt-1">Comparado con la primera versión, que usaba solo la base de datos.</div>
  </div>
  <div class="rounded-xl bg-gray-50 dark:bg-slate-800 ring-1 ring-gray-200 dark:ring-slate-700 p-4">
    <div class="text-2xl font-bold text-blue-700 dark:text-blue-300 leading-tight break-words">+25%</div>
    <div class="text-sm font-medium mt-1 dark:text-slate-200">Rendimiento (peticiones atendidas)</div>
    <div class="text-xs text-gray-500 dark:text-slate-400 mt-1">Comparado con la misma primera versión.</div>
  </div>
</div>

Hice pruebas de carga con Gatling con 1.000 reservas simultáneas.

No hubo reservas duplicadas.
