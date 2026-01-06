# StockFlow – Backend Engineering Intern Case Study

## Part 1 — Code Review & Debugging

### 1. Issues I Identified

**Technical & validation issues**
- No input validation: directly uses `data['name']`, `data['sku']`, etc. → missing fields cause 500 errors.
- No type/semantic checks on `price` or `initial_quantity` (could be negative or wrong type).
- Two separate `db.session.commit()` calls: product and inventory are saved in different transactions.
- No error handling around commits (e.g. unique constraint violations, DB failures).
- No structured error responses or HTTP status codes.

**Business logic / domain issues (from the case study)**
- Products can exist in multiple warehouses, but `Product` has a `warehouse_id` field → couples a product to one warehouse only.
- SKUs must be unique across the platform, but there is no uniqueness check or constraint handling.
- Price can be decimal values but is passed through without proper decimal handling.
- Some fields might be optional (e.g. `initial_quantity`, `warehouse_id`), but the code assumes they always exist.

### 2. Impact in Production

- **Random 500s** on simple client mistakes (missing fields, invalid types).
- **Data inconsistency**: product created but inventory insert fails → product with no stock row.
- **Violation of SKU rule**: duplicate SKUs break reporting, lookups, and integrations.
- **Multi-warehouse limitation**: keeping `warehouse_id` on `Product` makes it hard to support multiple warehouses later.
- **Poor UX & observability**: no clear error messages and no standardized responses.

### 3. How I Would Fix It

- Add basic validation for required fields and type checks.
- Treat price as a decimal type and prevent negative amounts.
- Wrap product + inventory creation inside a **single transaction** so either both succeed or both roll back.
- Model `warehouse_id` on the `Inventory` table (product is warehouse-agnostic).
- Enforce SKU uniqueness at the DB level (`UNIQUE` constraint) and handle `IntegrityError` to return `409 Conflict`.
- Return proper status codes (`400`, `409`, `201`) and JSON error bodies instead of generic failures.

My goal here is not to rewrite everything, but to make the endpoint **safer, more consistent, and aligned with the domain**.

---

## Part 2 — Database Design

### 1. Core Tables & Relationships 

- **companies** – tenants of the B2B SaaS.
- **warehouses** – `company_id` FK, a company can have multiple warehouses.
- **product_types** – holds type info and default low-stock thresholds.
- **products**  
  - Fields: `id`, `company_id`, `name`, `sku`, `type_id`, `price`, `is_bundle`, `custom_threshold`, timestamps.  
  - Constraints: `UNIQUE(sku)` or `UNIQUE(company_id, sku)` depending on business decision.
- **inventory**  
  - Fields: `product_id`, `warehouse_id`, `quantity`, timestamps.  
  - Constraint: `UNIQUE(product_id, warehouse_id)` so only one row per product-warehouse pair.
- **inventory_transactions**  
  - Tracks each change in quantity (`change_qty`, reason, reference order/adjustment, timestamps) for audit and history.
- **suppliers** – scoped to company (`company_id`, `name`, `contact_email`, etc.).
- **product_suppliers** – many-to-many between products and suppliers; includes `is_primary` and optional `lead_time_days`.
- **sales_orders** & **sales_order_items** – used to identify “recent sales activity” and to estimate days until stockout.

Bundles are represented with a **bundle_components** table:

- `bundle_id` (product with `is_bundle = true`)
- `component_id` (another product)
- `quantity_per_unit`

This lets one product represent a bundle made up of other products.

### 2. Gaps / Questions for the Product Team

Because the requirements are intentionally incomplete, I would ask:

- Is SKU uniqueness **global** across the platform or **per company**?
- Should low-stock thresholds be:
  - per product type,
  - per product,
  - or even per product **per warehouse**?
- When a bundle is sold, do we reduce:
  - stock of the bundle product, or
  - stock of its component products (or both)?
- What exactly counts as “recent sales activity”? Fixed (e.g. 30 days) or configurable per company?
- Do we need to record **who** performed each inventory change for auditing?
- Do we support warehouse-to-warehouse transfers as first-class operations?

### 3. Design Decisions & Justifications

- **Separation of concerns**: products describe *what* something is; inventory describes *where and how many*. This clean split supports multi-warehouse scenarios.
- **Inventory transactions** provide an audit trail and allow analytics over time instead of overwriting quantities.
- **Many-to-many product–supplier** relationship: reflects reality and enables “primary supplier” while keeping alternates.
- **Indexes & constraints**:
  - `UNIQUE(sku)` (or `(company_id, sku)`) enforces the SKU rule.
  - `UNIQUE(product_id, warehouse_id)` for `inventory`.
  - Indexes on `(product_id, created_at)` for transaction history.
  - Indexes on sales items `(product_id, warehouse_id)` for low-stock calculations.

I kept the schema simple enough to discuss and evolve, rather than fully optimizing for scale up front.

---

## Part 3 — Low-Stock Alerts API

**Endpoint:**  
`GET /api/companies/{company_id}/alerts/low-stock`

### 1. Business Rules Implemented (from the problem)

- Low-stock threshold varies by product type (and can be overridden per product).
- Only alert for products with **recent sales activity**.
- Must handle multiple warehouses per company.
- Include supplier info for reordering.
- Response must match the **expected JSON format** given in the case study.

### 2. Assumptions I Made

- “Recent sales activity” = last **30 days** of *completed* sales orders.
- Effective threshold = `product.custom_threshold` if set, otherwise `product_type.default_threshold`.
- Bundles themselves are not alerted on; the stock risk is on their component products.
- If a product has multiple suppliers, I prefer the one marked `is_primary`, otherwise any.

### 3. How the Endpoint Works (Conceptual)

1. Aggregate recent sales per `(product_id, warehouse_id)` over the last 30 days.
2. For each product+warehouse with sales:
   - Read current stock from `inventory`.
   - Compute the effective low-stock threshold.
   - Compute **average daily sales** in the window and derive `days_until_stockout = current_stock / avg_daily_sales`.
3. Pick a supplier for the product (primary if available).
4. If `current_stock <= threshold` and there is recent sales, include it in the alert list.

### 4. Response Format (Matches Spec)

The endpoint returns:

```json
{
  "alerts": [
    {
      "product_id": 123,
      "product_name": "Widget A",
      "sku": "WID-001",
      "warehouse_id": 456,
      "warehouse_name": "Main Warehouse",
      "current_stock": 5,
      "threshold": 20,
      "days_until_stockout": 12,
      "supplier": {
        "id": 789,
        "name": "Supplier Corp",
        "contact_email": "orders@supplier.com"
      }
    }
  ],
  "total_alerts": 1
}
