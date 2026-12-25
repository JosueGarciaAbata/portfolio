---
publishDate: 2026-06-18T10:00:00Z
title: Plataforma de citas médicas
excerpt: Una plataforma para clínicas con backend hexagonal en Spring Boot, seguridad JWT basada en roles y un panel de administración en React con métricas de citas en tiempo real.
image: ~/assets/images/projects/clinic.png
category: Projects
tags:
  - Java
  - Spring Boot
  - React
  - PostgreSQL
  - Flyway
  - OpenAPI
metadata:
  title: Plataforma de citas médicas — Backend hexagonal en Spring Boot y panel en React
  description: Plataforma de gestión de citas médicas con backend hexagonal en Java 21 y Spring Boot sobre PostgreSQL con Flyway, seguridad JWT basada en roles, API REST con OpenAPI, reserva de citas con detección de conflictos y un panel de administración en React.
---

<div class="not-prose flex flex-wrap gap-2 my-6">
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Java 21</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Spring Boot</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Arquitectura hexagonal</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">PostgreSQL</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Flyway</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Autenticación JWT</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">OpenAPI</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">React</span>
</div>

## El problema

Una clínica funciona gracias a sus citas. Cuando viven en papel o en herramientas dispersas, los horarios se
reservan dos veces, las ausencias se acumulan y los pacientes no saben si su cita sigue en pie.

## La solución

Una sola API centraliza todos los flujos. Un backend en Spring Boot, organizado en arquitectura hexagonal,
expone una API REST documentada sobre PostgreSQL con un esquema versionado con Flyway. El acceso se protege
con JWT y permisos por rol, y encima hay una aplicación web en React.

## Lo que hice

Contribuí al backend en Spring Boot, organizado en arquitectura hexagonal.

Ayudé a protegerlo con JWT y acceso basado en roles.

Ayudé a versionar el esquema de PostgreSQL con Flyway y a documentar la API REST con OpenAPI.

Construí el flujo de reserva de citas, con detección de conflictos.

Construí la gestión de médicos y pacientes, con búsqueda, filtros y paginación en el servidor.

Desarrollé el panel de administración en React, con métricas de citas en tiempo real.

Muestra las citas en vistas de calendario y agenda.

<div class="not-prose grid grid-cols-1 md:grid-cols-2 gap-6 my-8">
  <figure class="m-0 md:col-span-2">
    <img src="/images/projects/clinic/dashboard.png" alt="Panel de administración de citas médicas con contadores en vivo y un calendario" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700 bg-white" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Panel de citas con contadores en vivo y calendario.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/clinic/doctors.png" alt="Tabla de administración de médicos, especialidades, experiencia y calificaciones" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Gestión de médicos con especialidades, filtros y búsqueda.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/clinic/patients.png" alt="Tabla de administración de pacientes con estado y notas clínicas" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Gestión de pacientes con estado y notas clínicas.</figcaption>
  </figure>
</div>

## Enlaces

- **Repositorio:** [github.com/DRTX2/clinic](https://github.com/DRTX2/clinic)
