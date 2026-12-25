---
publishDate: 2026-08-31T10:00:00Z
title: Kronhos — Asistente interno con IA
excerpt: Un asistente de soporte RAG multi-tenant que responde preguntas a partir de los documentos, tickets y hojas de cálculo de cada empresa, en un chat web y en WhatsApp.
image: ~/assets/images/projects/kronhos.png
category: Projects
tags:
  - Python
  - FastAPI
  - Angular
  - AI
  - PostgreSQL
  - pgvector
  - RAG
  - WhatsApp
  - Azure
metadata:
  title: Kronhos — Asistente interno con IA y RAG sobre PostgreSQL y pgvector
  description: Plataforma de soporte con IA multi-tenant con RAG sobre PostgreSQL y pgvector, un orquestador de agentes propio, consultas a hojas de cálculo con DuckDB, WhatsApp, un panel de administración en Angular, CI/CD con GitHub Actions y monitoreo con Prometheus. Hecha con Python, FastAPI y Angular.
---

<div class="not-prose flex flex-wrap gap-2 my-6">
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Experiencia profesional</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Python / FastAPI</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Angular</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">PostgreSQL + pgvector</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">RAG</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">OpenAI</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">DuckDB</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">WhatsApp</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">GitHub Actions</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Prometheus / Grafana</span>
</div>

## El problema

Los equipos de soporte responden las mismas preguntas una y otra vez, y las respuestas están repartidas entre
documentos, tickets y hojas de cálculo. Encontrarlas toma tiempo, y cada persona responde un poco distinto.

## La solución

Un asistente que responde en español claro a partir de los documentos, tickets, preguntas frecuentes y hojas
de cálculo de la empresa, en un chat web y en WhatsApp. Cada empresa es un tenant con sus propios agentes,
conocimiento y número de WhatsApp. Responde directamente a los clientes y le quita preguntas repetitivas a un
equipo de soporte de cuatro personas.

<figure class="not-prose m-0 my-8">
  <img src="/images/projects/kronhos/architecture.png" alt="Arquitectura de la plataforma de soporte con IA de Kronhos en cinco capas" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700 bg-white" loading="lazy" decoding="async" />
  <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">La plataforma en cinco capas, desde los clientes y el borde hasta la aplicación, el núcleo de IA, y los datos y servicios externos.</figcaption>
</figure>

## Lo que hice

Construí el asistente RAG con Python, FastAPI, OpenAI y pgvector sobre PostgreSQL.

Responde preguntas en español a partir de los documentos, tickets y preguntas frecuentes de la empresa.

Escribí el orquestador de agentes con function calling, así cada agente usa solo las herramientas y APIs que
tiene asignadas.

Añadí consultas a hojas de cálculo con DuckDB, de solo lectura y con límites de tiempo y memoria.

Conecté los agentes a WhatsApp mediante webhooks.

Creé el panel de administración en Angular para configurar los asistentes, sus herramientas y los usuarios con
roles y JWT.

Configuré CI/CD con GitHub Actions, con migraciones automáticas y verificaciones de estado.

Se despliega en una máquina virtual Linux en Azure detrás de Nginx.

Añadí monitoreo con Prometheus y Grafana, con latencia de recuperación, latencia de generación y consumo de
tokens.

Hice pruebas de carga de la API de chat con k6: 632 peticiones con 10 usuarios virtuales y un p95 de 2,31 s.

<div class="not-prose grid grid-cols-1 md:grid-cols-2 gap-6 my-8">
  <figure class="m-0">
    <img src="/images/projects/kronhos/assistant.png" alt="Chat del asistente en el panel de administración" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700 bg-white" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">El asistente dentro del panel de administración.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/kronhos/conversations.png" alt="Panel de administración con las conversaciones de WhatsApp y su estado" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700 bg-white" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Conversaciones de WhatsApp con su estado.</figcaption>
  </figure>
</div>
