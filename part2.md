# Part 2: Database Design

```python
from datetime import datetime
from flask_sqlalchemy import SQLAlchemy

db = SQLAlchemy()


# Company Table
class Company(db.Model):
    __tablename__ = "companies"

    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(255), nullable=False)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)

    warehouses = db.relationship("Warehouse", backref="company", lazy=True)
    products = db.relationship("Product", backref="company", lazy=True)


# Warehouse Table
class Warehouse(db.Model):
    __tablename__ = "warehouses"

    id = db.Column(db.Integer, primary_key=True)
    company_id = db.Column(db.Integer, db.ForeignKey("companies.id"), nullable=False)
    name = db.Column(db.String(255), nullable=False)
    location = db.Column(db.Text)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)


# Product Table
class Product(db.Model):
    __tablename__ = "products"

    id = db.Column(db.Integer, primary_key=True)
    company_id = db.Column(db.Integer, db.ForeignKey("companies.id"), nullable=False)
    name = db.Column(db.String(255), nullable=False)
    sku = db.Column(db.String(100), unique=True, nullable=False)
    price = db.Column(db.Numeric(10, 2), nullable=False)

    # standard or bundle
    product_type = db.Column(db.String(50), default="standard")

    low_stock_threshold = db.Column(db.Integer, default=10)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)


# Inventory Table
class Inventory(db.Model):
    __tablename__ = "inventory"

    id = db.Column(db.Integer, primary_key=True)
    product_id = db.Column(db.Integer, db.ForeignKey("products.id"), nullable=False)
    warehouse_id = db.Column(db.Integer, db.ForeignKey("warehouses.id"), nullable=False)

    quantity = db.Column(db.Integer, default=0, nullable=False)
    updated_at = db.Column(db.DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)

    __table_args__ = (
        db.UniqueConstraint("product_id", "warehouse_id", name="unique_product_warehouse"),
    )


# Inventory Transaction History
class InventoryTransaction(db.Model):
    __tablename__ = "inventory_transactions"

    id = db.Column(db.Integer, primary_key=True)
    inventory_id = db.Column(db.Integer, db.ForeignKey("inventory.id"), nullable=False)

    # stock_in, stock_out, return, adjustment
    change_type = db.Column(db.String(50), nullable=False)

    quantity_changed = db.Column(db.Integer, nullable=False)
    previous_quantity = db.Column(db.Integer)
    new_quantity = db.Column(db.Integer)

    created_at = db.Column(db.DateTime, default=datetime.utcnow)


# Supplier Table
class Supplier(db.Model):
    __tablename__ = "suppliers"

    id = db.Column(db.Integer, primary_key=True)
    company_id = db.Column(db.Integer, db.ForeignKey("companies.id"), nullable=False)

    name = db.Column(db.String(255), nullable=False)
    contact_email = db.Column(db.String(255))
    phone = db.Column(db.String(50))

    created_at = db.Column(db.DateTime, default=datetime.utcnow)


# Supplier Product Mapping (Many-to-Many)
class SupplierProduct(db.Model):
    __tablename__ = "supplier_products"

    id = db.Column(db.Integer, primary_key=True)

    supplier_id = db.Column(db.Integer, db.ForeignKey("suppliers.id"), nullable=False)
    product_id = db.Column(db.Integer, db.ForeignKey("products.id"), nullable=False)

    supplier_sku = db.Column(db.String(100))
    supplier_price = db.Column(db.Numeric(10, 2))


# Product Bundle Mapping
class ProductBundle(db.Model):
    __tablename__ = "product_bundles"

    id = db.Column(db.Integer, primary_key=True)

    # Bundle product
    bundle_product_id = db.Column(db.Integer, db.ForeignKey("products.id"), nullable=False)

    # Individual component
    component_product_id = db.Column(db.Integer, db.ForeignKey("products.id"), nullable=False)

    quantity_required = db.Column(db.Integer, nullable=False)

## Design Decisions:

### 1. Separate Product and Inventory
I separated Product and Inventory because products can exist in multiple warehouses.
This avoids duplicate product records and supports better scalability.

---

### 2. Unique SKU Constraint
SKU is marked unique to prevent duplicate product identity across platform.

---

### 3. Inventory Transaction History
I added InventoryTransaction to track stock movement over time for:
- Sales
- Restocks
- Returns
- Manual adjustments

This is important for audit history and reporting.

---

### 4. SupplierProduct Mapping
This supports many-to-many relationships:
- One supplier → Many products
- One product → Multiple suppliers

---

### 5. ProductBundle Mapping
This allows bundle products (example: combo packs) to contain multiple component products.

---

## Missing Requirements / Questions:
Because requirements were incomplete, I would ask:

1. Is SKU globally unique or company-specific?
2. Can suppliers provide products to multiple companies?
3. Should warehouse-to-warehouse transfers be tracked?

---

## My Approach:
I focused on:
- Multi-warehouse support
- Clean normalization
- Scalability
- Supplier relationships
- Inventory history
- Future SaaS flexibility

---

## Final Note:
This design separates:

### Company → Business owner
### Warehouse → Storage location
### Product → Product identity
### Inventory → Warehouse stock
### Supplier → Product source
### Transactions → Inventory movement

This structure is scalable and practical for a real B2B inventory management platform.
```
