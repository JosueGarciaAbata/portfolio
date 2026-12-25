---
publishDate: 2026-06-11T10:00:00Z
title: Iron Zone — Gestión de gimnasios en Odoo
excerpt: Una plataforma Odoo 18 personalizada que reúne el sitio web, las membresías y la facturación de un gimnasio en un solo sistema, desplegada con Docker, Nginx y SSL.
image: ~/assets/images/projects/ironzone.png
category: Projects
tags:
  - Odoo
  - Python
  - XML
  - Docker
  - Nginx
metadata:
  title: Iron Zone — Plataforma de gestión de gimnasios en Odoo 18
  description: Solución de gestión de gimnasios construida como un ERP Odoo 18 personalizado, con un módulo de suscripciones para membresías y cobros recurrentes, gestión de roles y permisos, y despliegue con Docker, Nginx y certificados SSL de Certbot.
---

<div class="not-prose flex flex-wrap gap-2 my-6">
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Odoo 18</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Python</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Vistas XML</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Docker</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Nginx</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Certbot</span>
</div>

## El problema

Un gimnasio maneja a la vez membresías recurrentes, pagos, clases, contenido de entrenamiento y facturación.
Con herramientas dispersas, esa información se desincroniza y la operación diaria se vuelve difícil de
controlar.

## La solución

Todo vive en una sola plataforma Odoo 18, adaptada a la forma de trabajar del gimnasio. Las aplicaciones
nativas se amplían con módulos propios, así los visitantes ven los planes y se suscriben desde la tienda, y
cada orden se convierte en un cobro recurrente.

## Lo que hice

Desarrollé el módulo de suscripciones en Odoo, con Python y vistas XML.

Cubre membresías y cobros recurrentes.

Implementé la gestión de roles y permisos, con vistas administrativas.

El acceso a cada pantalla depende del rol del usuario.

Desplegué la solución con Docker e integración continua.

Configuré Nginx y los certificados SSL con Certbot.

Corregí errores en el sitio web y en las pruebas.

<div class="not-prose grid grid-cols-1 md:grid-cols-2 gap-6 my-8">
  <figure class="m-0 md:col-span-2">
    <img src="/images/projects/ironzone/membership-plans.png" alt="Planes de membresía en la tienda de Iron Zone" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Planes de membresía en la tienda.</figcaption>
  </figure>
</div>

## Enlaces

- **Código fuente:** [github.com/JoelBonillaG/iron_zone_odoo_das](https://github.com/JoelBonillaG/iron_zone_odoo_das)
