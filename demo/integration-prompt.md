# Build with SAP ERP

Connect a test SAP ERP OData service using a read-only account. Select the sales-order entity exposed by your service; technical names vary by installation. This is separate from the SAP Business One connector.

```text
Build a Noca flow named SAP Sales Order Lookup. Start from a manual form submission with a sales order number. Use the connected SAP OData connector’s Get entities action against the configured sales-order entity, filtering by the supplied order number. Return the order number, customer reference, status, and currency when those fields are exposed by the service. If no order matches or the lookup fails, show a clear error without exposing credentials or raw connection details. Do not create, update, or delete SAP records. Test with one known sandbox order and one nonexistent number; confirm the first returns the expected fields and the second gives a not-found result.
```
