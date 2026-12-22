# Web Modules and Configuration

<PageHeader />

Using the Rover ERP Web Client requires properly setup `SECURITY` records via `SECURITY.E`. In most cases, these permissions match what should be already present for the desktop application. However, there are cases where the web client module does not have a direct companion in the desktop version and those require completely new entries to the SECURITY records.

## Module / Routine Access

| Command     | Description                            |
| ----------- | -------------------------------------- |
| SECURITY.E2 | Login Access                           |
| DASHBOARD   | Dashboards                             |
| ACCOUNTING  | Accounting Module                      |
| AR.E        | POS Invoices / Accounting AR Tab       |
| AP.E        | Accounting AP Tab                      |
| GLCHART.E   | Accounting GL Tab                      |
| SO.E2       | Accounting Credit Hold Release Access  |
| CASH.E      | POS Receipt History and POF tabs       |
| CUST.Q      | Customer Module                        |
| FSO.E       | Field Services Module                  |
| INVENTORY   | Inventory Module Menu Item             |
| INV.Q       | Inventory Module                       |
| RECEIPTS.E  | Receipts within inventory module       |
| PARTS.E     | Parts Module                           |
| PSO.E       | Point of Sale Module                   |
| AR.E        | POS Invoices / Accounting AR Tab       |
| SHIP.E      | Allow creation of SHIP records in POS  |
| PRODUCTION  | Production Module Menu Item            |
| WO.E        | Production Scheduling                  |
| SO.E        | Sales Module (Sales Order tab)         |
| SOQUOTE.E   | Sales Module (Sales Quotes tab)        |
| SALEOPP.E   | Sales Module (Sales Opportunities tab) |
| PICKER.E    | Rover Scan Module                      |
| PHYS.BE     | Rover Scan Physical Count              |
| PHYS.BE2    | Rover Scan Physical Recount            |
| IT.BE       | Rover Scan Transfer                    |
| EMPTIME.BE3 | Rover Scan Start Job                   |
| EMPTIME.BE4 | Rover Scan End Job                     |
| SHIP.BE     | Rover Scan Scan Shipments              |
| ST.BE       | Rover Scan Shop Transaction            |
| ST.E3       | Rover Scan Wo Completion               |
| TICKET.E    | Ticketing Module                       |
| DATAIMPORT  | Import & Export Module (Import tab)    |
| DATAEXPORT  | Import & Export Module (Export tab)    |

## Data Import and Export

The **Import & Export** module is controlled by the `DATAIMPORT` and `DATAEXPORT` commands on the **Access Rights** tab of `SECURITY.E`. Neither command has a desktop counterpart, so add them as new entries to the security profile.

| Command         | Purpose                                                                     |
| --------------- | --------------------------------------------------------------------------- |
| DATAIMPORT      | Shows the **Import** tab. Check **View** to display the tab.                |
| DATAEXPORT      | Shows the **Export** tab. Check **View** to display the tab.                |
| DATAIMPORTADMIN | Reserved for future admin import features. Not currently enforced.          |
| DATAEXPORTADMIN | Reserved for future admin export features. Not currently enforced.          |

A user with either `DATAIMPORT` or `DATAEXPORT` sees **Import & Export** in the menu. The module opens on the **Import** tab when the user has `DATAIMPORT`, otherwise on the **Export** tab.

### File-Level Access

`DATAIMPORT` and `DATAEXPORT` grant access to the module only. The files a user can work with are controlled by the entry command for each file. For example, `PARTS.E` controls the `PARTS` file.

| File    | Entry Command | Import | Export |
| ------- | ------------- | ------ | ------ |
| COST    | COST.E        | Yes    | Yes    |
| CUST    | CUST.E        | Yes    | No     |
| PARTS   | PARTS.E       | Yes    | Yes    |
| ROUTING | ROUTING.E     | Yes    | Yes    |

- **Import**: The file appears in the list when the user has its entry command. Uploading and processing records requires both **Add** and **Chg** rights on that command.
- **Export**: The file appears in the list when the user has **View** rights on its entry command.

If a user has no eligible files, the tab displays a permissions error.

<PageFooter />
