---
title: "iDurbar"
aliases:
  - /projects/baalvo/
date: 2026-01-15
label: "Platform"
period: "2026 — present"
link: "https://idurbar.com"
linkLabel: "idurbar.com"
description: "A multi-vertical marketplace platform covering real estate, jobs, salon booking, and second-hand goods."
blurb: "Multi-vertical marketplace SaaS spanning real estate, jobs, salon booking, and second-hand goods, built as a set of TypeScript services and React dashboards."
stack:
  - "TypeScript"
  - "Node.js"
  - "React"
  - "PostgreSQL"
  - "Redis"
  - "Kafka"
  - "Elasticsearch"
  - "Docker"
---

iDurbar is a marketplace platform that brings several businesses under one roof: real estate, a job board, beauty and salon booking, and a second-hand marketplace. Vendors, customers, and admins each get their own dashboard.

It's a company product, so this page stays at the level of what I worked on rather than how the system is put together.

## My role

I architected the platform: how it splits into services, how they talk to each other, and the pipeline that builds and ships them.

## What the work looks like

The platform is a TypeScript monorepo of backend services and React frontends. Most of the interesting problems sit in the seams between them rather than in the CRUD:

- **Permissions.** Multi-tenant access control, where the same person can be a vendor in one place and a customer in another.
- **Real-time.** Chat and price negotiation that feel immediate, because in a marketplace haggling is the product.
- **Location.** "Near me" is the main question for listings and salons, so geospatial search is a first-class concern.
- **Async work.** Services talk through events and background jobs instead of waiting on each other, and product search stays fast as the catalog grows.
- **Shipping.** Builds and deploys used to be manual at every release. Now they're automated end to end.
