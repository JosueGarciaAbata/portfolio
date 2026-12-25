---
publishDate: 2026-06-10T10:00:00Z
title: Sistema de gestión hospitalaria
excerpt: Una plataforma hospitalaria hecha con microservicios Spring Boot detrás de un único API gateway, con autenticación JWT centralizada y una base de datos particionada por centro médico.
image: ~/assets/images/projects/hospital-micro.png
category: Projects
tags:
  - Java
  - Spring Boot
  - Spring Cloud
  - Microservices
  - Docker
  - Azure
  - PostgreSQL
metadata:
  title: Sistema de gestión hospitalaria — Microservicios Spring Boot en Azure
  description: Plataforma hospitalaria de microservicios con Spring Cloud Gateway, descubrimiento de servicios con Eureka, Circuit Breaker, autenticación JWT centralizada, PostgreSQL distribuido con Citus, frontend en React y despliegue en Azure con Docker.
---

<div class="not-prose flex flex-wrap gap-2 my-6">
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Microservicios</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Spring Boot</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Spring Cloud Gateway</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Eureka</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Autenticación JWT</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Citus / PostgreSQL</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Docker</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Azure</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">React</span>
</div>

## El problema

Un hospital es varios departamentos a la vez: acceso, administración, consultas y reportes. En un solo
monolito esas responsabilidades se enredan, escalan mal y se vuelve riesgoso cambiarlas.

## La solución

Cada responsabilidad vive en su propio servicio Spring Boot. Un gateway es el único punto de entrada, un
registro permite que los servicios se encuentren y un servicio central emite el JWT en el que confía todo el
sistema. Los datos están en PostgreSQL, particionados por centro médico para repartir la carga a medida que
crece la red, y encima hay una interfaz en React.

<figure class="not-prose m-0 my-8">
  <img src="/images/projects/hospital/architecture.png" alt="Diagrama de la arquitectura de microservicios con gateway, Eureka, servicios y PostgreSQL" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700 bg-white" loading="lazy" decoding="async" />
  <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Gateway, descubrimiento con Eureka, servicios y base de datos de un vistazo.</figcaption>
</figure>

## Lo que hice

Desarrollé el servicio de autenticación que emite el JWT.

Construí el API Gateway como único punto de entrada.

Configuré Eureka para que los servicios se descubran entre sí.

Añadí Circuit Breaker para que el fallo de un servicio no tumbe a los demás.

Construí los módulos de pacientes y reportes.

Aporté las pantallas de gestión de pacientes y de inicio de sesión en React.

Configuré PostgreSQL distribuido con Citus, particionado por centro médico.

Desplegué los microservicios en Azure con Docker.

<div class="not-prose grid grid-cols-1 md:grid-cols-2 gap-6 my-8">
  <figure class="m-0">
    <img src="/images/projects/hospital/login.png" alt="Pantalla de inicio de sesión de la plataforma hospitalaria" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Inicio de sesión seguro en la plataforma.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/hospital/reports-dashboard.png" alt="Panel de reportes con gráficos de análisis de consultas" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Análisis de consultas en el panel de reportes.</figcaption>
  </figure>
</div>

## Enlaces

- **Backend:** [github.com/JosueGarciaAbata/hospital-management-system](https://github.com/JosueGarciaAbata/hospital-management-system)
- **Frontend:** [github.com/DavidJosueP2/Hospital-Front](https://github.com/DavidJosueP2/Hospital-Front)
