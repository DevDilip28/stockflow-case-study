# Part 1: Code Review & Debugging

## Problems I found in the given code:

### 1. No validation for input fields

The code directly uses `data['name']`, `data['sku']`, etc.  
If any field is missing, the API can crash.

### Impact:

- Server error
- Poor user experience
- Invalid requests not handled properly

### Fix:

Validate required fields before processing.

---

### 2. SKU uniqueness is missing

Requirements say SKU must be unique across platform.

### Impact:

- Duplicate products
- Inventory confusion

### Fix:

Check if SKU already exists before insertion.

---

### 3. Product is directly linked to one warehouse

The code stores `warehouse_id` inside Product.

### Problem:

Products can exist in multiple warehouses, so warehouse should not be tied directly to Product.

### Impact:

- Duplicate product records
- Poor scalability
- Bad database normalization

### Fix:

Store warehouse-product relationship through Inventory table only.

---

### 4. Two separate commits

Product is committed first, then inventory.

### Impact:

If inventory creation fails:

- Product exists
- Inventory missing
- Inconsistent data

### Fix:

Use one transaction for both operations.

---

### 5. Price precision issue

Price can be decimal, but direct handling may cause precision issues.

### Impact:

- Billing mistakes
- Financial inaccuracies

### Fix:

Use Decimal type.

---

### 6. No warehouse validation

Warehouse ID may be invalid.

### Impact:

- Broken inventory records
- Invalid references

### Fix:

Check warehouse exists before creation.

---

### 7. No error handling

No try/except or rollback.

### Impact:

- App crashes
- Partial data insertion
- Hard debugging

### Fix:

Add proper exception handling and rollback.

---

## Corrected Code:

```python
from decimal import Decimal

@app.route('/api/products', methods=['POST'])
def create_product():
    try:
        data = request.json

        required_fields = ['name', 'sku', 'price', 'warehouse_id']
        for field in required_fields:
            if field not in data:
                return {"error": f"{field} is required"}, 400

        existing_product = Product.query.filter_by(sku=data['sku']).first()

        if existing_product:
            return {"error": "SKU already exists"}, 409

        warehouse = Warehouse.query.get(data['warehouse_id'])
        if not warehouse:
            return {"error": "Warehouse not found"}, 404

        product = Product(
            name=data['name'],
            sku=data['sku'],
            price=Decimal(str(data['price']))
        )

        db.session.add(product)
        db.session.flush()

        inventory = Inventory(
            product_id=product.id,
            warehouse_id=data['warehouse_id'],
            quantity=data.get('initial_quantity', 0)
        )

        db.session.add(inventory)
        db.session.commit()

        return {
            "message": "Product created successfully",
            "product_id": product.id
        }, 201

    except Exception as e:
        db.session.rollback()
        return {
            "error": "Product creation failed",
            "details": str(e)
        }, 500

---

# My Approach:
I focused on improving both technical reliability and business logic.

Main priorities:
- Prevent invalid product creation
- Ensure SKU uniqueness
- Support scalable multi-warehouse design
- Avoid partial database writes
- Improve financial accuracy with decimal-safe pricing

---

# Assumptions:
Because requirements were incomplete, I assumed:

- SKU is globally unique across the platform
- Products can exist in multiple warehouses
- `initial_quantity` should default to 0 if missing
- Price should support decimal precision
- Product and inventory should be handled separately

---

# Final Note:
The biggest design issue in the original code was mixing product creation with warehouse-specific inventory too tightly.

### Better structure:
**Product** → Product details
**Inventory** → Warehouse-specific quantity

This makes the system more scalable, normalized, and practical for a real B2B SaaS inventory platform.
```
