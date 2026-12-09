## 🔐 Pieza 6 · Ciberseguridad

| Dato / sistema | Objetivo afectado | Riesgo | Medida |
|---|---|---|---|
| 📇 **Datos de clientes de las reservas** (nombre, correo y teléfono) | 🔒 Confidencialidad | Un correo falso de un «proveedor» roba la contraseña del SaaS de reservas y se filtran los datos de los clientes, lo que puede acabar en una sanción del RGPD | Verificación en dos pasos en el SaaS y formación del personal para reconocer correos de phishing |
| 🧾 **TPV y comandas** (pedidos, cobros, facturas VeriFactu) | ⚡ Disponibilidad | Un *ransomware* o una caída deja el TPV parado en pleno servicio de cena: no se pueden tomar comandas ni cobrar | Copias de seguridad automáticas en la nube (SaaS) más una copia fuera del local probada cada mes, y router 4G/5G de respaldo |
| 🌡️ **Sensores IoT de las cámaras y datos de inventario** | ✏️ Integridad | Un camarero que ya no trabaja aquí sigue teniendo la contraseña, o un sensor sin actualizar es atacado y se modifican las temperaturas o el stock sin que nadie se entere | Permisos mínimos y retirar los accesos el día que alguien se va, actualizar el firmware de los sensores y separar en VLAN la Wi-Fi de clientes y la de sistemas (VLAN OT de cocina) |
