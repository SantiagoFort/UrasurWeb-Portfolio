# UrasurWeb — Commercial Quotation System

**C# · ASP.NET Core MVC · SQL Server**

I started this project in December 2026 to simplify a real workflow at a medical supplies company. Preparing a quotation involved switching between spreadsheets and the existing management system to find products, customer prices and stock information. My first goal was to bring the quotation process into one application.

The first version is functional in a local testing environment. It is not yet deployed in production.

## What I built

- A catalog of customers and products.
- Customer-specific pricing, currency and validity dates.
- Creation and editing of quotations, with VAT and totals calculated automatically.
- Quotation history and status tracking.
- Export to Excel using the company's existing templates, with print and PDF output.
- A responsive interface and a dashboard with data from SQL Server.

## How it works

```mermaid
flowchart LR
    U[User] --> V[Razor views]
    V <--> C[MVC controllers]
    C <--> R[Repositories and services]
    R <--> D[(SQL Server)]
    R --> E[Excel export]
```

I used ASP.NET Core MVC to keep the interface separate from the application logic. The repository pattern helps keep SQL operations out of controllers. Data access uses ADO.NET, parameterized operations and stored procedures. Transactions help keep related quotation records consistent.

The quotation workflow connects customer prices to individual line items. Each quotation retains its own information rather than depending on the current customer price for historical records.

## Main tools

| Area | Technology |
| --- | --- |
| Application | C#, .NET 11, ASP.NET Core MVC |
| Database | SQL Server, SQL, ADO.NET |
| Interface | Razor, HTML, CSS, JavaScript, Bootstrap |
| Excel export | ClosedXML, Open XML |
| Development | VS Code, SSMS, Git |

## What I learned

This project gave me a chance to apply relational database design and programming concepts from my studies at ORT to a real business problem. Building it with AI assistance also helped me practice reviewing code, understanding implementation decisions, configuring the application and troubleshooting errors.

## Next steps

- Authentication and role-based access.
- Bulk import of commercial data from spreadsheets.
- Secure remote access and production deployment.
- A demonstration environment using fictional data.

## About this repository

This is a public technical case study, not the commercial application's source code. The original repository remains private to protect business information. No customer records, company prices, credentials or proprietary templates are included here.

[Santiago Fort](https://github.com/SantiagoFort) · Montevideo, Uruguay
