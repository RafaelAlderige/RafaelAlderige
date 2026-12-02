<p align="center">
  <img width="100%" src="./profile-banner.svg" alt="Rafael — Computer Science at UNIFEOB. Software development, data modeling, and BI.">
</p>

## About

I'm a Computer Science student at UNIFEOB. I build applications and study how to model the data behind them, from database design to reporting.

## Featured Projects

| **RVLABEL** | **OficinaOS** |
| :--- | :--- |
| **UNIFEOB team project** | **Workshop management software** |
| An e-commerce project for a clothing store in Jacutinga. The project covers a Flutter app, a React storefront, a MySQL database, and a six-page Power BI report. | A system for auto repair shops to manage customers, vehicles, estimates, and work orders. |
| [Explore the technical case study](#rvlabel-case-study) | [Visit the website](https://oficinaosbr.cloud) |

## Technical Stack

**Programming** — Object-oriented programming and application logic.

<img alt="Dart" src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&amp;logo=dart&amp;logoColor=white"> <img alt="OOP" src="https://img.shields.io/badge/OOP-37445D?style=flat-square">

**Data modeling** — Conceptual, logical, and relational models. SQL and document databases.

<img alt="SQL" src="https://img.shields.io/badge/SQL-344964?style=flat-square"> <img alt="NoSQL" src="https://img.shields.io/badge/NoSQL-344964?style=flat-square"> <img alt="MySQL Workbench" src="https://img.shields.io/badge/MySQL%20Workbench-005C83?style=flat-square&amp;logo=mysql&amp;logoColor=white"> <img alt="Firebase" src="https://img.shields.io/badge/Firebase-A64413?style=flat-square&amp;logo=firebase&amp;logoColor=white"> <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-176B48?style=flat-square&amp;logo=mongodb&amp;logoColor=white">

**Business intelligence** — Data preparation, dimensional modeling, measures, and dashboards.

<img alt="Power BI" src="https://img.shields.io/badge/Power%20BI-79510A?style=flat-square"> <img alt="Power Query" src="https://img.shields.io/badge/Power%20Query-675013?style=flat-square"> <img alt="DAX" src="https://img.shields.io/badge/DAX-675013?style=flat-square">

## RVLABEL case study

The team built a digital storefront and a reporting workflow for a clothing retailer. Shoppers can browse products, add items to a cart, and continue checkout through WhatsApp. The application also records orders through a Node.js API, and the store can review sales and stock in Power BI.

| Area | What we built |
| :--- | :--- |
| **Database design** | A relational model in MySQL Workbench for products, color and size variants, stock, orders, and order items. Inventory updates and order creation run in a single database transaction. |
| **Dart and OOP** | A Flutter storefront and a Dart terminal demo. Product and cart classes encapsulate validation and apply different behavior to clothing and accessories. |
| **Business intelligence** | A Power BI report fed by MySQL reporting views. The star schema models sales, inventory, and targets. DAX measures track revenue, average order value, and margins across six report pages. |

**Report pages** · Overview, Sales, Inventory, Customers, Team Targets, and Products & Customers.

<details>
<summary>View the system architecture</summary>

```mermaid
flowchart LR
    App["Flutter app"] --> API["Node.js API"]
    Site["React storefront"] --> API
    App --> WhatsApp["WhatsApp checkout"]
    Site --> WhatsApp
    API --> DB["MySQL"]
    DB -->|Reporting views| BI["Power BI"]
```

</details>
