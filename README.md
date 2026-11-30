# Order-Management-Application
Manages all the technical objects for the Order Management Application

This Order Management Application is an enterprise-grade, end-to-end order-to-cash (O2C) system built on Oracle APEX. It centralizes the entire lifecycle of a customer order—from initial order entry and credit validation to warehouse fulfilment, carrier shipping, invoicing, and financial reporting within a single low-code web interface.

**Core Modules & Navigation**
The application is organized into functional modules accessible via the top navigation bar:
1. Organizations: Manages business units, customers, and organizational hierarchies.
2. Order Management: Handles order creation, validation, pricing/tax calculations, and status tracking.
3. Inventory: Tracks real-time stock levels (INV_ONHAND) and allocates stock to active orders (INV_RESERVATIONS).
4. Warehouse & Shipping: Orchestrates fulfilment steps including pick release, picking, packing, and shipping, alongside third-party logistics integrations (DHL, FedEx, UPS, Maersk).
5. Invoice & Receipt (Accounts Receivable): Automates invoice generation upon shipment confirmation, tracks payment collections, and manages customer balances.
6. Approvals: Enforces multi-level approval workflows (Order Creator, Manager, Finance, Sales Director) when orders exceed defined thresholds or credit limits.
7. Configurations & Review: Supports system rules, pricing/tax engines, and analytical dashboards (Order, Inventory, Shipment, and financial dashboards). 

**End-to-End Business Process**
The system enforces a structured 12-step order workflow with built-in exception handling:
1.	Order Capture & Validation: Orders start in DRAFT status, undergo automated validation (item active, quantity > 0, price not null), and move to ENTERED.
2.	Credit & Inventory Checks: Evaluates customer credit exposure (placing orders ON_HOLD if limits are exceeded) and checks stock availability (reserving inventory or flagging items as BACKORDERED).
3.	Approval Routing: Routes high-value orders through a hierarchical approval matrix (PENDING_APPROVAL -> APPROVED or REJECTED).
4.	Fulfilment & Logistics: Releases approved orders to the warehouse (READY_TO_PICK -> PICKED -> PACKED -> SHIPPED), generating tracking numbers and Bills of Lading.
5.	Billing & Closure: Triggers invoicing upon shipment (INVOICED), records full or partial receipts (PARTIALLY_PAID / PAID), and closes the order (CLOSED) once all items are shipped and paid. (Cancellations are restricted to pre-shipment stages; post-shipment cancellations require a separate return workflow.) 

**Technical Architecture (Oracle APEX)**
1. Presentation Layer: Built with Oracle APEX's responsive UI components, interactive forms, approval worklists, and real-time analytics dashboards.
2. Database Layer: Backed by a normalized Oracle relational schema featuring core transactional tables such as OM_ORDER_HEADERS, OM_ORDER_LINES, INV_ONHAND, INV_RESERVATIONS, CREDIT_HOLDS, OM_APPROVALS, WMS_PICKS, SHIPMENTS, AR_INVOICES, and AR_RECEIPTS.
3. External Integration: Connects via REST/SOAP APIs to external ERP and financial systems (General Ledger, Accounts Payable/Receivable, and external pricing/logistics providers). 
