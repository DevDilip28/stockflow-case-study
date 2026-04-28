# Part 3: API Implementation — Low Stock Alerts

## Assumptions:
Before implementation, I made a few assumptions because requirements were incomplete:

- Each product has a `low_stock_threshold`
- Recent sales activity means product had at least one `stock_out` transaction in last 30 days
- `days_until_stockout` is estimated using average daily sales
- If no recent sales exist, product is ignored
- Primary supplier is fetched from `SupplierProduct`

---

## API Endpoint:
### GET /api/companies/<company_id>/alerts/low-stock

```python
from datetime import datetime, timedelta
from flask import jsonify

@app.route('/api/companies/<int:company_id>/alerts/low-stock', methods=['GET'])
def get_low_stock_alerts(company_id):
    try:
        alerts = []

        # get all workhouse 
        warehouses = Warehouse.query.filter_by(company_id=company_id).all()

        for warehouse in warehouses:

            inventory_items = (
                db.session.query(Inventory, Product)
                    .join(Product, Inventory.product_id == Product.id)
                    .filter(
                    Inventory.warehouse_id == warehouse.id,
                    Product.company_id == company_id
                    )
                    .all()
            )

            for inventory, product in inventory_items:

                # low stock check 
                if inventory.quantity >= product.low_stock_threshold:
                    continue

                # recent sales in last 30 days
                recent_sales = InventoryTransaction.query.filter(
                    InventoryTransaction.inventory_id == inventory.id,
                    InventoryTransaction.change_type == "stock_out",
                    InventoryTransaction.created_at >= datetime.utcnow() - timedelta(days=30)
                ).all()

                # skip if no recent sales
                if not recent_sales:
                    continue

                total_units_sold = sum(abs(sale.quantity_changed) for sale in recent_sales)
                avg_daily_sales = total_units_sold / 30 if total_units_sold > 0 else 0

                # avoid division by zero
                if avg_daily_sales == 0:
                    days_until_stockout = None
                else:
                    days_until_stockout = round(inventory.quantity / avg_daily_sales)

                # supplier lookup
                supplier_mapping = SupplierProduct.query.filter_by(product_id=product.id).first()

                supplier_data = None

                if supplier_mapping:
                    supplier = Supplier.query.get(supplier_mapping.supplier_id)

                    if supplier:
                        supplier_data = {
                            "id": supplier.id,
                            "name": supplier.name,
                            "contact_email": supplier.contact_email
                        }

                alerts.append({
                    "product_id": product.id,
                    "product_name": product.name,
                    "sku": product.sku,
                    "warehouse_id": warehouse.id,
                    "warehouse_name": warehouse.name,
                    "current_stock": inventory.quantity,
                    "threshold": product.low_stock_threshold,
                    "days_until_stockout": days_until_stockout,
                    "supplier": supplier_data
                })

        return jsonify({
            "alerts": alerts,
            "total_alerts": len(alerts)
        }), 200

    except Exception as e:
        return jsonify({
            "error": "Failed to fetch low stock alerts",
            "details": str(e)
        }), 500
