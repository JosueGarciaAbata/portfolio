---
publishDate: 2026-09-28T10:00:00Z
title: Brunexa Bank — Banca en línea
excerpt: Un banco en línea donde los clientes se registran con verificación de identidad mediante AWS Textract y Rekognition, desplegado en AWS con Terraform.
category: Projects
image: ~/assets/images/projects/brunexa.png
tags:
  - Java
  - Spring Boot
  - PostgreSQL
  - AWS
  - Terraform
  - k6
  - Security
metadata:
  title: Brunexa Bank — Banca en línea con verificación biométrica de identidad en AWS
  description: Plataforma de banca en línea con lectura de documentos de identidad (Textract), prueba de vida y comparación facial (Rekognition), prevención de registros duplicados y despliegue en producción en AWS con Terraform, ECS Fargate, RDS y CloudFront. Java, Spring Boot, React y PostgreSQL.
---

<div class="not-prose flex flex-wrap gap-2 my-6">
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Verificación de identidad</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Java 21 / Spring Boot</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">PostgreSQL</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">AWS Textract</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">AWS Rekognition</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Terraform</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">k6</span>
</div>

## El problema

En un banco, la confianza empieza en la puerta de entrada. La plataforma debía confirmar que cada cliente
nuevo es una persona real con un documento real, y que nadie se registra dos veces.

## La solución

El registro pide un correo confirmado, el número de identificación y fotos del documento. AWS Textract lee el
documento, y Rekognition comprueba que haya una persona real frente a la cámara y que su rostro coincida con
la foto del documento. Toda la plataforma corre en AWS, con el frontend en S3 y CloudFront, la API en ECS
Fargate detrás de un balanceador de carga con HTTPS, y PostgreSQL en RDS.

## Lo que hice

Construí el módulo de verificación de identidad.

Leí cédulas y pasaportes con AWS Textract.

Comparé la foto del documento con una selfie en vivo usando Rekognition.

Añadí una prueba de vida facial, para que la foto de una persona no pueda pasar.

Evité registros duplicados buscando cada rostro en una colección indexada de Rekognition.

El navegador recibe credenciales de corta duración limitadas a la prueba de vida, mediante STS y un rol de IAM
dedicado, así ninguna clave permanente de AWS llega al cliente.

Guardé en PostgreSQL la confianza de la prueba de vida y la similitud facial de cada verificación.

Escribí 18 pruebas unitarias para los servicios de OCR y de credenciales.

Desplegué la plataforma en AWS con Terraform, incluyendo la red, la base de datos, el balanceador de carga, el
servicio de ECS, CloudFront, S3, los certificados y Secrets Manager.

La red sigue el principio de mínimo privilegio, con la base de datos en subredes aisladas y accesible solo
desde el backend.

Cada versión se sube a ECR con una etiqueta inmutable, así se puede volver a cualquier versión anterior.

Hice pruebas de carga de la API pública en producción con k6, usando 10, 50 y 100 usuarios virtuales.

Con 10 usuarios se cumplieron todos los objetivos, y con 100 usuarios la latencia creció de forma gradual en
lugar de fallar.

## Pantallas

<div class="not-prose grid grid-cols-1 md:grid-cols-2 gap-6 my-8">
  <figure class="m-0 md:col-span-2">
    <img src="/images/projects/brunexa/signup-identity.png" alt="Paso del registro de Brunexa que pide el número de identificación y fotos de ambos lados de la cédula" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700 bg-white" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Paso del registro con el número de identificación, el consentimiento biométrico y ambos lados de la cédula.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/brunexa/aws-ecr.png" alt="Repositorio de ECR con las imágenes del backend y etiquetas de despliegue inmutables" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">ECR guarda cada versión del backend con una etiqueta inmutable.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/brunexa/aws-cloudfront.png" alt="Distribución de CloudFront del frontend con dominio propio y certificado" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">CloudFront con dominio propio y un certificado de ACM.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/brunexa/aws-s3.png" alt="Bucket privado de S3 con el build del frontend" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">S3 con el build estático del frontend.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/brunexa/aws-secrets.png" alt="Secrets Manager con el secreto de la aplicación" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Secrets Manager mantiene las credenciales fuera de la imagen y del repositorio.</figcaption>
  </figure>
</div>
