---
publishDate: 2026-12-24T10:00:00Z
title: Cuadra — Payment Reconciliation
excerpt: Matches sales with bank movements. A smart agent proposes and a person decides.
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
  title: Cuadra — Payment Reconciliation
  description: A payment reconciliation app that matches orders with bank movements using rules, and an AI agent that proposes while a person decides. ASP.NET Core, Angular, PostgreSQL Row Level Security, Docker, Prometheus and Grafana.
---

<div class="not-prose flex flex-wrap gap-2 my-6">
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Personal Project</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Demo Data</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">ASP.NET Core</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Angular</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">PostgreSQL</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Microsoft Agent Framework</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Docker</span>
  <span class="inline-flex items-center rounded-full bg-slate-200 dark:bg-slate-700 text-muted dark:text-slate-300 px-3 py-0.5 text-sm font-medium">Prometheus / Grafana</span>
</div>

## The problem

A store sells through gateways, banks and wallets, and the money that arrives rarely matches what was sold:
fees, duplicate charges, lost confirmations, payments under another name. Checking it by hand is slow.

## The solution

Cuadra compares what a store sold with what it actually received. The team uploads the bank statement and the
system finds which order each deposit belongs to, by reference, amount, date and name. Anything unclear goes to
review, where an agent looks into the case and suggests what to do. The decision is always made by a person.

## How it works

Rules run first and AI second. Clear cases need no model call, which keeps cost low and results predictable.

The agent is read-only. It is built with Microsoft Agent Framework, with a daily call limit and the cost of each call recorded.

Data is isolated in the database. PostgreSQL Row Level Security keeps each store's data apart, even if the code misses a filter.

The audit trail is append-only. The application can't edit or delete it.

## Built with

ASP.NET Core 10, Angular 21, PostgreSQL 17, Docker, Prometheus and Grafana, with integration tests for store
isolation, roles and duplicate imports.

## The application

<div class="not-prose grid grid-cols-1 md:grid-cols-2 gap-6 my-8">
  <figure class="m-0 md:col-span-2">
    <img src="/images/projects/cuadra/agent.png" alt="Order detail with the matching signals, the suggestion of the AI agent and the approve and reject buttons" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">The agent explains its suggestion, a person decides.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/cuadra/exceptions.png" alt="Queue of pending payments with their cause and age" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Review queue.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/cuadra/batch-match.png" alt="Dialog to match one bank deposit with several orders" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">One deposit can pay several orders.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/cuadra/metrics.png" alt="Metrics page with match rate, open exceptions by cause and agent cost per day" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Match rate, open cases and agent cost, with demo data.</figcaption>
  </figure>
  <figure class="m-0">
    <img src="/images/projects/cuadra/audit.png" alt="Audit trail listing the proposals made by the AI agent" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">Audit trail.</figcaption>
  </figure>
  <figure class="m-0 md:col-span-2">
    <img src="/images/projects/cuadra/grafana.png" alt="Grafana dashboard with requests, latency, agent calls, agent cost and API memory" class="w-full rounded-lg shadow-lg ring-1 ring-gray-200 dark:ring-slate-700" loading="lazy" decoding="async" />
    <figcaption class="mt-2 text-sm text-center text-gray-500 dark:text-slate-400">API and agent monitoring in Grafana.</figcaption>
  </figure>
</div>
