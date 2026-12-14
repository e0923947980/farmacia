# Diagrama de base de datos (modelo lógico)

```mermaid
erDiagram
    farmacia {
        int id_farmacia PK
        varchar nombre UK
        varchar direccion
        varchar zona
    }
    usuario {
        int id_usuario PK
        varchar nombre_usuario UK
        varchar clave_hash
        varchar rol
        integer id_farmacia FK
    }
    proveedor {
        int id_proveedor PK
        varchar ruc UK
        varchar nombre
        varchar telefono
    }
    producto {
        int id_producto PK
        integer id_proveedor FK
        varchar nombre
        varchar categoria
        numeric precio
    }
    inventario {
        int id_inventario PK
        integer id_farmacia FK
        integer id_producto FK
        varchar lote
        date fecha_caducidad
        integer stock
    }
    movimiento_inventario {
        int id_movimiento_inventario PK
        integer id_inventario FK
        integer id_usuario FK
        varchar tipo
        integer cantidad
        timestamp fecha
    }
    cliente {
        int id_cliente PK
        varchar identificacion UK
        varchar nombre
        varchar tipo
        varchar segmento
        varchar direccion
        varchar zona
    }
    ruta {
        int id_ruta PK
        integer id_repartidor FK
        date fecha
        varchar zona
        varchar placa_vehiculo
        integer capacidad_vehiculo
    }
    pedido {
        int id_pedido PK
        integer id_cliente FK
        integer id_farmacia FK
        integer id_usuario FK
        integer id_ruta FK
        timestamp fecha
        varchar canal
        varchar estado
    }
    detalle_pedido {
        int id_detalle_pedido PK
        integer id_pedido FK
        integer id_inventario FK
        integer cantidad
        numeric precio_unitario
    }
    farmacia |o--o{ usuario : "id_farmacia"
    proveedor ||--o{ producto : "id_proveedor"
    farmacia ||--o{ inventario : "id_farmacia"
    producto ||--o{ inventario : "id_producto"
    inventario ||--o{ movimiento_inventario : "id_inventario"
    usuario ||--o{ movimiento_inventario : "id_usuario"
    usuario ||--o{ ruta : "id_repartidor"
    cliente ||--o{ pedido : "id_cliente"
    farmacia ||--o{ pedido : "id_farmacia"
    usuario ||--o{ pedido : "id_usuario"
    ruta |o--o{ pedido : "id_ruta"
    pedido ||--o{ detalle_pedido : "id_pedido"
    inventario ||--o{ detalle_pedido : "id_inventario"
```
