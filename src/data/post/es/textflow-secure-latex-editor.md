---
publishDate: 2026-11-20T10:00:00Z
title: TextFlow — Editor LaTeX seguro
excerpt: Un editor LaTeX web construido alrededor de la seguridad, con compilación aislada y protección en cada capa, desde HTTPS en AWS hasta el almacenamiento cifrado.
image: ~/assets/images/projects/textflow.png
category: Projects
tags:
  - Angular
  - Spring Boot
  - PostgreSQL
  - Docker
  - AWS
  - Security
metadata:
  title: TextFlow — Editor LaTeX seguro con compilación aislada en AWS
  description: Un editor web para escribir, compilar y compartir documentos LaTeX con seguridad integrada. Compilación aislada en Docker, cifrado entre capas, HTTPS con AWS Certificate Manager, quality gate de SonarQube e infraestructura de AWS definida con CloudFormation. Angular, Spring Boot, PostgreSQL y Docker.
---

<div class="not-prose flex flex-wrap gap-2 my-6">
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Seguridad de aplicaciones</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Compilación aislada</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Angular</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Spring Boot</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">PostgreSQL</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Docker</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">AWS / CloudFormation</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">SonarQube</span>
</div>

## El problema

Un servicio que compila código ajeno y guarda documentos privados es un objetivo real. En TextFlow la
seguridad fue primero y el editor después: cómo mantener protegidos los datos mientras cruzan cada capa de una
aplicación web.

## La solución

TextFlow protege los datos en cada capa. Entre el navegador y el servidor, el tráfico va por HTTPS a través de
CloudFront, con un certificado de AWS Certificate Manager, TLS 1.2 o superior, HSTS y cabeceras seguras. Entre
el frontend y el backend, los datos se cifran además con dos capas de aplicación compartidas por ambos lados.
Entre el backend y la base de datos, una tercera capa usa una clave que existe solo en el servidor, así la
base de datos guarda únicamente texto cifrado y un hash SHA-256 para la integridad.

La compilación está aislada. Cada documento se construye en su propio contenedor temporal de Docker, con
límite de tiempo y sin acceso a los datos ni a los secretos de la aplicación. Además, el servidor valida cada
petición según el rol del usuario en el proyecto.

<figure class="not-prose m-0 my-8">
  <img src="/images/projects/textflow/architecture.png" alt="Arquitectura de TextFlow en AWS, los usuarios pasan por CloudFront a una instancia EC2 que ejecuta el frontend, el backend, el entorno aislado de LaTeX y PostgreSQL en Docker, con los secretos en Secrets Manager" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700 bg-white" loading="lazy" decoding="async" />
  <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">La infraestructura de AWS, definida como un stack de CloudFormation y vista en Template Studio.</figcaption>
</figure>

## Lo que hice

Emití el certificado TLS con AWS Certificate Manager y puse la aplicación detrás de HTTPS.

Construí el compilador y el visor de PDF, ejecutando cada documento en un contenedor aislado de Docker.

Añadí importación y exportación en ZIP, y Ctrl+S guarda, compila y almacena cifrado el último PDF.

Configuré SonarQube en CI para bloquear cambios con problemas de calidad y resolví 82 hallazgos de seguridad y
confiabilidad.

Refactoricé un servicio grande en 8 componentes más pequeños para facilitar su mantenimiento.

Resolví 54 vulnerabilidades en dependencias y analicé la seguridad de la aplicación con Trivy y OWASP ZAP.

Hice pruebas de carga con k6 a 50 usuarios, con el 95% de las respuestas por debajo de 109 ms.

## El editor

<div class="not-prose grid grid-cols-1 md:grid-cols-2 gap-6 my-8">
  <figure class="m-0 md:col-span-2">
    <img src="/images/projects/textflow/editor.png" alt="Editor de TextFlow con el código LaTeX, el asistente de IA y el PDF compilado lado a lado" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700 bg-white" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Código fuente, asistente de IA que explica los errores de compilación y el PDF compilado.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/textflow/history.png" alt="Historial de cambios con las diferencias entre versiones de un documento LaTeX" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Historial de cambios de cada documento.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/textflow/visual-editor.png" alt="Modo de edición visual junto al PDF compilado" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Modo visual.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/textflow/login.png" alt="Pantalla de inicio de sesión con correo y contraseña o con Google" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Inicio de sesión con correo o Google.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/textflow/labels.png" alt="Diálogo para crear una etiqueta para un proyecto" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Etiquetas para organizar proyectos.</figcaption>
  </figure>
  <figure class="m-0 md:col-span-2">
    <img src="/images/projects/textflow/light-mode.png" alt="Panel de proyectos en modo claro con el menú de la cuenta abierto" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Panel de proyectos con temas claro y oscuro.</figcaption>
  </figure>
</div>
