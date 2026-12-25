---
publishDate: 2026-06-15T10:00:00Z
title: PetSafe — Gestión de clínicas veterinarias
excerpt: Una plataforma full stack para administrar una clínica veterinaria, con citas, cola de atención en tiempo real y adopciones, hecha con NestJS y Angular y desplegada en un VPS.
image: ~/assets/images/projects/petsafe.png
category: Projects
tags:
  - NestJS
  - Angular
  - TypeScript
  - PostgreSQL
  - WebSockets
  - Docker
metadata:
  title: PetSafe — Plataforma de gestión de clínicas veterinarias (NestJS y Angular)
  description: Plataforma full stack para clínicas veterinarias hecha con NestJS y Angular sobre PostgreSQL, con agenda de citas, cola de atención en tiempo real con WebSockets, adopciones, reportes, autenticación JWT, pruebas con Playwright y despliegue en producción en un VPS.
---

<div class="not-prose flex flex-wrap gap-2 my-6">
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">NestJS</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Angular</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">TypeScript</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">PostgreSQL</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">WebSockets</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Docker</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Playwright</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Nginx</span>
</div>

## El problema

Una clínica veterinaria maneja dueños y mascotas, solicitudes de citas y una cola de espera en vivo. En papel
o en herramientas dispersas, esa información se fragmenta y cuesta mantener en orden la operación diaria.

## La solución

Una sola API centraliza todos los flujos. Un backend en NestJS expone una API REST documentada sobre
PostgreSQL, una interfaz en Angular la convierte en las pantallas que usa la clínica y WebSockets mantiene la
cola de espera sincronizada en tiempo real.

## Lo que hice

Desarrollé módulos full stack con Angular, NestJS y PostgreSQL.

Cubren la agenda de citas, las mascotas y sus dueños, las adopciones, la configuración y los reportes.

Construí un panel con métricas diarias y semanales de citas.

Implementé la cola de atención en tiempo real con WebSockets.

Añadí la autenticación JWT y la documentación con OpenAPI.

Construí el conjunto de pruebas con Playwright.

Contribuí al pipeline de CI/CD y al despliegue en producción en un VPS.

Ese despliegue usa Docker, Nginx, certificados SSL de Certbot y gestión del dominio con Cloudflare.

<div class="not-prose grid grid-cols-1 md:grid-cols-2 gap-6 my-8">
  <figure class="m-0">
    <img src="/images/projects/petsafe/login.png" alt="Pantalla de inicio de sesión de PetSafe" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Inicio de sesión en la plataforma de la clínica.</figcaption>
  </figure>
</div>
