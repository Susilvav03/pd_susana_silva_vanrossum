# ExpertSoft

## Descripción
Web site with **Node.js + Express + PostgreSQL** to manage the financial information of the ExpertSoft's clients:
- **Clients**, **Transactions** (related with **Invoices**)
- Environment variables with **dotenv**.
- In the **frontend** you will be able to, read, update and delete clients and also upload clients, invoices or transactions in a massive way, you will be able to see advanced queries to see how much each client have paid to `ExpertSoft` and you also would be able to filter the transactions by the platform that was made (Nequi or Daviplata)

> Structure:
```
/data
  clients.csv
  invoices.csv
  transactions.csv
/node_modules
/public
  app.js
  index.html
  styles.css
/scripts
  load_csv.js
  run_ddl.js
/sql
  ddl.sql
/src
  /config
    db.js
  /controllers
    advancedController.js
    clientsController.js
    uploadController.js
  /middleware
    errorHandler.js
    upload.js
    validate.js
  /routes
    advanced.js
    clients.js
    upload.js
  index.html
.env
package.json
README.md

```

---

## Normalization
![MR ExpertSoft](pd_susana_silva_vanrossum.drawio.png)
What I essentially did was to create groups of information that was similar, that was not repeating, was atomized and then I made the relations (One client can have lots of invoices and each invoice belong to only one client 1:N)(One invoice can be paid by multiple transactions and each transaction belongs to only one invoice)

---

## Installation:
### Requirements
- Node.js 18+
- PostgreSQL 13+

### Steps
1. Clone the repository and enter into the project.
2. Instala dependencias backend:
   ```bash
   npm install
   ```
3. Creaate and fill the database and tables:
   ```bash
   npm db:ddl
   ```
---

## How to use:
1. Run the server:
   ```bash
   npm run dev
   ```
2. Healthcheck:
```
GET http://localhost:3000/health  -> { "ok": true, "time": "..." }
```
3. Open `http://localhost:3000/`

---

## How to upload info from a CSV
### From the backend
1. Add the CSV to the file "data" with the name clients.csv, invoices.csv or transactions.csv depending on to wich one do you want to add information
2. Copy this into the bash
   ```bash
   npm db:load:csv
   ```
### From the frontend
1. Go to the section: `Upload CSV`
2. Select the table to wich you want to add information
3. Click on `choose a file`
4. Click on `upload`
5. If everything its okay the information will be added, if not, you will see an **error message** indicating why is not possible to add

---
## Advanced queries

1. Total paid per client

```sql
  SELECT clients.id, clients.name, COALESCE(SUM(invoices.paid), 0) AS total_paid
      FROM clients
      JOIN invoices ON invoices.id_client = clients.id
      GROUP BY clients.id, clients.name
      ORDER BY total_paid DESC, clients.name ASC;
```


2. Show transactions by platform

```sql
  SELECT
    t.platform,
    t.id   AS transaction_id,
    c.name AS client_name,
    c.id   AS client_id,
    i.id   AS invoice_id
  FROM transactions AS t
  JOIN invoices AS i
    ON i.id = t.id_invoice
  JOIN clients AS c
    ON c.id = i.id_client
  WHERE t.platform = 'Nequi';
```

---

## Tech used
- **Node.js**, **Express**
- **PostgreSQL**, **pg**
- **dotenv**, **cors**
- **multer** + **csv-parse** 

---

> Things to do:
1. be able to create a client from the front end
2. Make an advance query to show the the Invoices that their transaction was not completed
3. Create collection in Postman

### Developer data:
Name: Susana Silva Vallejo
Clan: Van Rossum
Email: susan122003@gmail.com
