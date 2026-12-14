# Product Backlog - Farmacia SaludVida

| ID | Historia de usuario | Prioridad |
|----|---------------------|-----------|
| HU01 | Como administrador quiero gestionar usuarios y roles para que cada persona realice solo las operaciones autorizadas. | Alta |
| HU02 | Como administrador quiero registrar productos con su categoría y laboratorio proveedor para mantener el catálogo. | Alta |
| HU03 | Como responsable de farmacia quiero controlar el stock, los movimientos y las caducidades de mi farmacia para evitar pérdidas. | Alta |
| HU04 | Como vendedor quiero registrar clientes y sus pedidos para atender ventas en farmacia y en línea. | Alta |
| HU05 | Como personal de distribución quiero asignar pedidos a rutas para entregarlos a tiempo. | Media |

## Criterios de aceptación

### HU01 - Usuarios y roles
- El nombre de usuario no se repite.
- Cada usuario tiene un rol: ADMINISTRADOR, VENDEDOR, RESPONSABLE_FARMACIA o DISTRIBUCION.
- Un usuario solo puede ejecutar las operaciones de su rol.

### HU02 - Productos
- Todo producto tiene una categoría y un laboratorio proveedor.
- El precio es mayor que cero.

### HU03 - Inventario por farmacia
- Cada farmacia maneja su propio stock por lote.
- El stock nunca es negativo.
- Toda entrada, salida o ajuste queda registrado como movimiento.
- Se pueden consultar los lotes próximos a caducar.

### HU04 - Clientes y pedidos
- El cliente es PARTICULAR o EMPRESA.
- El cliente se clasifica en NUEVO, FRECUENTE o MAYORISTA según frecuencia y volumen de compra.
- No se vende un producto vencido ni sin existencias.
- El pedido pasa por los estados REGISTRADO, PREPARADO, EN_RUTA y ENTREGADO, o CANCELADO.

### HU05 - Rutas de distribución
- La ruta considera la zona del cliente.
- La carga no supera la capacidad del vehículo.
- El repartidor debe estar disponible en esa fecha.
