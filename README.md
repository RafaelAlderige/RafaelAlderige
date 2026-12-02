<h1 align="center">Rafael Alderige</h1>
<p align="center"><strong>Computer Science · UNIFEOB</strong></p>

<table>
<tr>
<td width="49%" valign="middle">

### About Me

I'm a **Computer Science student** focused on building scalable, intelligent solutions that solve real-world problems.

</td>
<td width="51%" align="center" valign="middle">
<img width="400" src="./query-flow.svg" alt="Animated SQL query that groups sales data by category and displays the result in a bar chart.">
</td>
</tr>
</table>

## Main Stack

<h3 align="center">Programming</h3>
<table align="center">
<tr>
<td align="center" valign="middle" width="145"><img width="56" height="56" alt="Dart" src="./technology-stack.svg?v=8da974d#dart"><br><strong>Dart</strong></td>
<td align="center" valign="middle" width="145"><img width="56" height="56" alt="Object-oriented programming" src="./technology-stack.svg?v=8da974d#oop"><br><strong>OOP</strong></td>
</tr>
</table>

<h3 align="center">Data Modeling</h3>
<table align="center">
<thead><tr>
<th align="center" valign="middle"><img width="56" height="56" alt="SQL" src="./technology-stack.svg?v=8da974d#sql"><br><strong>SQL</strong></th>
<th align="center" valign="middle" colspan="2"><img width="56" height="56" alt="NoSQL" src="./technology-stack.svg?v=8da974d#nosql"><br><strong>NoSQL</strong></th>
</tr></thead>
<tbody><tr>
<td align="center" valign="middle" width="156"><img width="56" height="56" alt="MySQL Workbench" src="./technology-stack.svg?v=8da974d#mysql"><br><strong>MySQL Workbench</strong></td>
<td align="center" valign="middle" width="125"><img width="56" height="56" alt="Firebase" src="./technology-stack.svg?v=8da974d#firebase"><br><strong>Firebase</strong></td>
<td align="center" valign="middle" width="125"><img width="56" height="56" alt="MongoDB" src="./technology-stack.svg?v=8da974d#mongodb"><br><strong>MongoDB</strong></td>
</tr></tbody>
</table>

<h3 align="center">Business Intelligence</h3>
<p align="center">
<img width="56" height="56" alt="Power BI" src="./technology-stack.svg?v=8da974d#powerbi"><br><strong>Power BI</strong><br><sub>Power Query · DAX</sub>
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
