
## 🔗 Mapa de la cadena de valor

```mermaid
flowchart LR
    A["🛒 Compras<br><small>Proveedores, stock</small>"] --> B["📱 Pedido<br><small>TPV y QR</small>"]
    B --> C["👨‍🍳 Cocina<br><small>Pantalla KDS</small>"]
    C --> D["🍽️ Servicio<br><small>A la mesa</small>"]
    D --> E["💳 Cobro<br><small>TPV o QR</small>"]

    S["🧩 Actividades de apoyo<br><small>Personal, gestión e IT: wifi, red, software y datos de ventas</small>"]

    classDef digital fill:#0f5132,stroke:#2ea043,color:#fff
    classDef manual fill:#444,stroke:#888,color:#fff
    class B,C,E digital
    class A,D manual
```
