<h1 align="center">Rafael Alderige</h1>
<p align="center"><strong>Computer Science · UNIFEOB</strong></p>

### About Me

<img align="right" width="46%" src="./query-flow.svg?v=ranked-revenue" alt="Animated SQL query that joins order items to products, calculates revenue, and ranks the top three categories.">

I study Computer Science at UNIFEOB. I like designing the classes that represent a business and the database tables that connect them. In Power BI, I use that same data to understand how the business is doing.

I'm a **Computer Science student** focused on building scalable, intelligent solutions that solve real-world problems.

<br clear="all">

## Main Stack

<h3 align="center">Programming</h3>
<p align="center">
  <img width="408" src="./stack-rows.svg#programming" alt="Dart and OOP">
</p>

<h3 align="center">Data Modeling</h3>
<p align="center">
  <img width="408" src="./stack-rows.svg#data-modeling" alt="MySQL Workbench, Firebase, and MongoDB">
</p>

<h3 align="center">Business Intelligence</h3>
<p align="center">
  <img width="408" src="./stack-rows.svg#business-intelligence" alt="Power BI">
  <br><sub>Power Query · DAX</sub>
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

## Contact

<p align="center">
  <a href="mailto:rafaelalderige@gmail.com" title="rafaelalderige@gmail.com"><img height="28" alt="Gmail — rafaelalderige@gmail.com" src="https://img.shields.io/badge/Gmail-B64039?style=for-the-badge&amp;logo=gmail&amp;logoColor=white"></a>
  &nbsp;
  <a href="https://www.instagram.com/rafaelalderige/" title="@rafaelalderige"><img height="28" alt="Instagram — @rafaelalderige" src="https://img.shields.io/badge/Instagram-B82E65?style=for-the-badge&amp;logo=instagram&amp;logoColor=white"></a>
</p>
