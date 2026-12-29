# GroceryOS

**Point of sale and store management for grocery shops. Runs on the web, on Windows and on Android, and keeps working offline.**

🔗 **Live site:** [groceryos.website](https://groceryos.website) (sign-in required) · 📧 Contact: support@groceryos.website

> This repository is a showcase. The source code is private.

![Dashboard](screenshots/dashboard.png)

---

## What it does

| Area | Highlights |
| --- | --- |
| **Point of sale** | Barcode and search checkout. Cash, card, split and customer-credit payments. Hold and resume a cart. Custom open-price items. Weighed goods from scale barcodes. VAT handled per product. Printable receipts. |
| **Offline selling** | The till keeps selling when the connection drops, then sends the waiting sales by itself. Each sale is stored only once. |
| **Shifts & cash count** | Open and close the drawer with counted cash. Expected cash, shortages and overages for managers. |
| **Printing** | Receipt printers, cash drawer and product barcode labels. |
| **Returns & refunds** | Partial or full returns against any sale. Cash, card or store-credit refunds. Returned stock can go back on the shelf. |
| **Inventory** | Stock per branch. Adjustments with reasons. Branch-to-branch transfers. Full movement history. |
| **Expiry & batches** | Lot and expiry tracking, with first-expiring-first-out selling. Expiring-soon alerts and write-offs. |
| **Reordering** | Low-stock detection and reorder suggestions sized from sales, turned into purchase orders in one click. |
| **Purchasing** | Purchase orders with suppliers. Receiving stock updates inventory and batches. |
| **Customers & loyalty** | Customer accounts, credit limits, payments, ledger and loyalty points. |
| **Finance & HR** | Expenses, employees (salary, visa and document expiry), and profit & loss. |
| **Reports** | Sales, inventory valuation, sales by category, expenses, payroll and P&L. |
| **Multi-store** | Multiple companies and branches. Role-based access (Super Admin, Store Manager, Cashier, Warehouse). Audit log. |

## Platforms

- **Web**: any modern browser
- **Windows**: desktop installer (`.exe`)
- **Android**: native app (`.apk`)
- **Offline-first**: the catalogue syncs to the device, so the shop keeps selling when the internet drops, and sales are sent when it returns.

## Screenshots

| | |
| --- | --- |
| ![Point of sale](screenshots/pos.png) | ![Receipt](screenshots/receipt.png) |
| **Point of sale** | **Receipt with partial return** |
| ![Stock levels](screenshots/inventory.png) | ![Reports](screenshots/reports.png) |
| **Stock levels** | **Reports** |
| ![Products](screenshots/products.png) | ![Reorder](screenshots/reorder.png) |
| **Products** | **Reorder suggestions** |

## Built with

React · TypeScript · Vite · TanStack Query · IndexedDB and WatermelonDB (offline) · Electron · Capacitor · Node.js · Express · Prisma · PostgreSQL · Redis

---

© 2026 GroceryOS. All rights reserved.
