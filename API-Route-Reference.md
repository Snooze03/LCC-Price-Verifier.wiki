The local_server exposes one main API endpoint: `/price/:barcode`. The local_client invokes this endpoint to fetch the product description and pricing information for a scanned barcode.

- To keep the application resource-efficient and highly performant, a raw MySQL query is used. This ensures minimal overhead and rapid response times on the sales floor:
```javascript
const [rows] = await FASTIFY.mysql.query(
    `SELECT invupc.INUMBR, invupc.IUPC, best_price.description, best_price.price
    FROM invupc
    INNER JOIN best_price 
    ON invupc.INUMBR = best_price.primary_sku
    WHERE invupc.IUPC = ?`,
    [barcode],
);
```
> ⚠️**Schema Uniformity Assumption:** This logic operates on the assumption that all physical store branches have an identical database schema structure. Based on current system evaluations, all live database layers share this exact schema, ensuring consistent query resolution across different locations.