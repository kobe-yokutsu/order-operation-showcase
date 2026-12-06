# order-operation — Order Management for Made-to-Order Shoes

> Public overview of a private project. This repository exists so reviewers and collaborators can see what the system is; the production code lives in a private repository and can be shared on request.

## What it is

A web-based order management system for **Kobe Yohkutsu (KOBE YOKUTSUTEN)**, a made-to-order shoe retailer in Kobe, Japan. It replaces spreadsheet-based order operations with a single flow from order intake to production paperwork.

Every pair is made to order, so each order produces its own specification sheet, purchase orders to suppliers and cutters, and a materials list. Doing that by hand in spreadsheets was slow and error-prone; this system generates the documents from one order record.

## What it automates

- **Order intake** for made-to-order shoes — model, size, materials, options, customer measurements
- **Specification sheet generation (PDF)** for the workshop
- **Purchase order issuance** to material suppliers and cutting workshops
- **Materials aggregation** — quantities of leather, soles, heels and parts calculated per order

## Stack

- **Frontend:** React + TypeScript (Vite)
- **Backend:** Express (Node.js / TypeScript), Prisma ORM
- **Database:** PostgreSQL
- **Deployment:** Docker, migrating to Railway

## Status

In active development (work in progress, not yet in production use). Designed and built by the shop's founder — a non-engineer — using AI coding tools, while running the business.

## Builder

- Yuka Sasakura — Founder, CEO, Kobe Yohkutsu Co., Ltd.
- GitHub: [@kobe-yt](https://github.com/kobe-yt)
- Organisation: [kobe-yokutsu](https://github.com/kobe-yokutsu)
- X: [@sasakuraYu](https://x.com/sasakuraYu)
- Main repository (private): https://github.com/kobe-yokutsu/order-operation
