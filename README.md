<h1 align="center">Rafael Alderige</h1>
<p align="center"><strong>Computer Science · UNIFEOB</strong></p>

<table>
<tr>
<td width="50%" valign="top">

### About Me

I study Computer Science at UNIFEOB. I like designing the classes that represent a business and the database tables that connect them. In Power BI, I use that same data to understand how the business is doing.

</td>
<td width="50%" valign="top">

### Currently Learning

- Object-oriented programming in Dart
- Relational and NoSQL data modeling
- Business intelligence with Power BI

</td>
</tr>
</table>

## Main Stack

<h3 align="center">Programming</h3>
<p align="center">
  <img width="56" height="56" alt="Dart" title="Dart" src="./technology-stack.svg?v=8da974d#dart">
  &ensp;
  <img width="56" height="56" alt="Object-oriented programming" title="Object-oriented programming" src="./technology-stack.svg?v=8da974d#oop">
  <br>
  <sub>Dart · Object-oriented programming</sub>
</p>

<h3 align="center">Data Modeling</h3>
<p align="center">
  <img width="56" height="56" alt="SQL" title="SQL" src="./technology-stack.svg?v=8da974d#sql">
  &ensp;
  <img width="56" height="56" alt="NoSQL" title="NoSQL" src="./technology-stack.svg?v=8da974d#nosql">
  &ensp;
  <img width="56" height="56" alt="MySQL Workbench" title="MySQL Workbench" src="./technology-stack.svg?v=8da974d#mysql">
  &ensp;
  <img width="56" height="56" alt="Firebase" title="Firebase" src="./technology-stack.svg?v=8da974d#firebase">
  &ensp;
  <img width="56" height="56" alt="MongoDB" title="MongoDB" src="./technology-stack.svg?v=8da974d#mongodb">
  <br>
  <sub>SQL · NoSQL · MySQL Workbench · Firebase · MongoDB</sub>
</p>

<h3 align="center">Business Intelligence</h3>
<p align="center">
  <img width="56" height="56" alt="Power BI" title="Power BI" src="./technology-stack.svg?v=8da974d#powerbi">
  <br>
  <sub>Power BI · Power Query · DAX</sub>
</p>

## Featured Projects

| RVLABEL | OficinaOS |
| :--- | :--- |
| A team project for a clothing store in Jacutinga. We built a Flutter app and a React storefront backed by MySQL, then used Power BI to analyze sales and inventory. | Workshop management software for tracking customers, vehicles, estimates, and work orders. Owners can send estimates to customers for approval on their phones. [Visit OficinaOS](https://oficinaosbr.cloud) |

<details>
<summary><strong>Explore the RVLABEL case study</strong></summary>

### From checkout to reporting

Customers browse products, choose a color and size, and add items to their cart. They can continue checkout on WhatsApp. The Node.js API records orders in MySQL, and the reporting views feed Power BI.

| Area | Implementation |
| :--- | :--- |
| **Data modeling** | We modeled products, variants, stock, orders, and order items in MySQL Workbench. A transaction keeps order creation and inventory updates together. |
| **Dart and OOP** | The app and terminal demo use product and cart classes. Clothing and accessories implement different sizing rules. |
| **Business intelligence** | A star schema connects sales, inventory, and targets to the report dimensions. DAX measures calculate revenue, average order value, and margins. |

The six report pages cover overview, sales, inventory, customers, team targets, and product and customer analysis.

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
