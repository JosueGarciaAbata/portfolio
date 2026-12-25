---
publishDate: 2026-06-14T10:00:00Z
title: Reconocimiento de placas y monitoreo vehicular
excerpt: Un sistema de visión por computadora que lee placas y estima la velocidad de los vehículos para que un operador las revise.
image: ~/assets/images/projects/plate-ocr.png
category: Projects
tags:
  - Python
  - Computer Vision
  - YOLOv11
  - PyTorch
  - FastAPI
metadata:
  title: Reconocimiento de placas y monitoreo vehicular
  description: Pipeline de visión por computadora que detecta placas con YOLOv11, segmenta caracteres con U-Net y estima la velocidad con líneas virtuales, integrado en una aplicación web de monitoreo con FastAPI.
---

<div class="not-prose flex flex-wrap gap-2 my-6">
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Python</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">YOLOv11</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">U-Net</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">PyTorch</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">FastAPI</span>
</div>

## El problema

Dentro de un campus o un recinto privado, identificar vehículos y controlar su velocidad suele depender de una
persona que mira y anota. Es lento, subjetivo y no deja un registro claro.

## La solución

Un solo pipeline de visión continuo. Un detector ubica la placa, los caracteres se segmentan y se leen, y el
resultado se valida contra el formato de placa ecuatoriano. Dos líneas virtuales sobre la imagen miden la
velocidad.

## Lo que hice

Desarrollé la detección de placas con YOLOv11.

Añadí la segmentación de caracteres con U-Net.

Posprocesé el OCR para descartar caracteres falsos, como tornillos y regiones espurias.

Implementé la estimación de velocidad con líneas virtuales.

Integré el flujo en una aplicación web de monitoreo con FastAPI.

Lo evalué con 74 vehículos reales.

<div class="not-prose grid grid-cols-1 md:grid-cols-2 gap-4 my-8">
  <div class="rounded-xl bg-gray-50 dark:bg-slate-800 ring-1 ring-gray-200 dark:ring-slate-700 p-4">
    <div class="text-2xl font-bold text-blue-700 dark:text-blue-300 leading-tight break-words">94.59%</div>
    <div class="text-sm font-medium mt-1 dark:text-slate-200">Exactitud de placa completa</div>
    <div class="text-xs text-gray-500 dark:text-slate-400 mt-1">70 de 74 vehículos leídos correctamente, donde un solo carácter equivocado invalida la placa.</div>
  </div>
  <div class="rounded-xl bg-gray-50 dark:bg-slate-800 ring-1 ring-gray-200 dark:ring-slate-700 p-4">
    <div class="text-2xl font-bold text-blue-700 dark:text-blue-300 leading-tight break-words">96.13%</div>
    <div class="text-sm font-medium mt-1 dark:text-slate-200">mAP50 del detector</div>
    <div class="text-xs text-gray-500 dark:text-slate-400 mt-1">Detección de placas con YOLOv11.</div>
  </div>
</div>

<div class="not-prose grid grid-cols-1 md:grid-cols-2 gap-6 my-8">
  <figure class="m-0 md:col-span-2">
    <img src="/images/projects/plate-ocr/cv-pipeline.png" alt="Repetición del proceso de visión por computadora: detección, segmentación y reconocimiento de cada carácter de una placa" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Repetición de la detección, la segmentación y el reconocimiento de cada carácter de una placa.</figcaption>
  </figure>
</div>

## Enlaces

- **Código fuente:** [github.com/JoelBonillaG/Plate_Detection_Segmentation_OCR](https://github.com/JoelBonillaG/Plate_Detection_Segmentation_OCR)
