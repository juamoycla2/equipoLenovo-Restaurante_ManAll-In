
### 🚀 Mirando al Sprint 2

Con el diagnóstico tecnológico hecho, el siguiente paso es que esa digitalización sea **sostenible**: medir nuestro impacto ambiental, social y de gobernanza (ASG), analizar los retos y empezar a proponer medidas.

## 🌱 Sostenibilidad

### ❓ ¿Qué es la sostenibilidad?

> La sostenibilidad es la capacidad de una empresa para hacer su trabajo y satisfacer sus necesidades **sin comprometer los recursos ni el medio ambiente del futuro**.

---

### 🎯 Nuestros 4 ODS

Los 4 Objetivos de Desarrollo Sostenible que más se van a aplicar en nuestro proyecto son:

| ODS | Objetivo | Cómo lo aplicamos |
|---|---|---|
| 💼 **ODS 8** | Trabajo decente y crecimiento económico | Garantizar los derechos mínimos de nuestros trabajadores y el crecimiento económico de la pyme |
| ♻️ **ODS 12** | Producción y consumo responsables | Consumo responsable tanto del inventario del local como de la energía que gastamos |
| ⚡ **ODS 7** | Energía asequible y no contaminante | Usar energía limpia para el funcionamiento del local |
| 💧 **ODS 6** | Agua limpia y saneamiento | Reducir el gasto de agua en lo posible y reutilizar, una vez saneada, el agua que se pueda |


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

> 🟩 **Verde:** paso digitalizado con el proyecto IT/OT

---

## 👥 ¿A quién le afecta la pyme?

### Grupos de interés

| Grupo | Cómo le afecta | Interés | Influencia |
|---|---|:---:|:---:|
| 🧑‍🤝‍🧑 **Clientes** | Piden y pagan más rápido y con menos errores | 🔴 Alto | 🔴 Alta |
| 🧑‍🍳 **Camareros** | Se ahorran viajes a la barra y atienden más mesas, pero necesitan formación | 🔴 Alto | 🟡 Media |
| 👨‍🍳 **Cocineros** | Reciben las comandas claras y al momento en la pantalla | 🔴 Alto | 🟡 Media |
| 💼 **Dueños o gerencia** | Invierten en el sistema y a cambio controlan mejor ventas, costes y stock | 🔴 Alto | 🔴 Alta |
| 🥬 **Proveedores de alimentos** | Reciben pedidos más ajustados y regulares | 🟡 Medio | 🟡 Media |
| 🖥️ **Proveedor tecnológico** | Instala el sistema y da el soporte; si falla, el negocio se para | 🟡 Medio | 🔴 Alta |
| 🏦 **Bancos y pasarelas de pago** | Cobran una comisión por cada pago con tarjeta o QR | 🟢 Bajo | 🟡 Media |
| 🏛️ **Administración pública** | Exige cumplir con VeriFactu, el RGPD y la normativa de sanidad | 🟢 Bajo | 🔴 Alta |
| 🏘️ **Vecinos** | La pyme crea empleo en la zona, pero puede causar ruido | 🟢 Bajo | 🟢 Baja |

# Mapa ASG

## Mapa

### 🌱 Tabla ESG – ManAll-In

| ODS (sección) | Hecho concreto de ManAll-In | Riesgo / Oportunidad | Por qué importa | Cómo lo aplicamos |
|---|---|---|---|---|
| 🌡️ **ODS 13 – Acción por el clima** (Ambiental) | Las cámaras frigoríficas y la cocina funcionan todo el día sin medir su consumo, y las cartas y comandas se hacen en papel | ⚠️ **Riesgo:** la factura eléctrica crece sin control<br>✅ **Oportunidad:** ahorrar energía con IoT | La energía es uno de los mayores gastos de un restaurante y es parte de los "gastos ocultos" (#3) | Sensores IoT en las cámaras, carta QR y proveedores km 0 |
| 🐟 **ODS 14 – Vida submarina** (Ambiental) | Compramos pescado a **[X proveedores]** sin comprobar su origen, y el *take away* usa envases de plástico | ⚠️ **Riesgo:** sanciones por los plásticos de un solo uso<br>✅ **Oportunidad:** una imagen de marca sostenible | La sobrepesca encarece el producto y los clientes valoran cada vez más el origen | Pescado con sello MSC/ASC y envases compostables para llevar |
| ⚖️ **ODS 5 – Igualdad de género** (Social) | La plantilla son **[X personas, X mujeres]** y no hay registro salarial | ⚠️ **Riesgo:** multa por no tener registro salarial (RD 902/2020)<br>✅ **Oportunidad:** retener talento | Es obligatorio para todas las empresas y afecta al ambiente de trabajo | Registro salarial y criterios de ascenso transparentes |
| 🦺 **ODS 8 – Trabajo decente** (Social) | En cocina se trabaja con freidoras, cuchillos y suelos mojados, y los turnos se apuntan en la agenda | ⚠️ **Riesgo:** accidentes laborales y bajas<br>✅ **Oportunidad:** turnos digitales más justos | Una baja en un equipo pequeño paraliza el servicio | Formación en PRL (Ley 31/1995), EPIs y registro horario digital |
| 🏛️ **ODS 16 – Instituciones sólidas** (Gobernanza) | Usamos monodosis en sala y envases de plástico no reciclables para llevar | ⚠️ **Riesgo:** sanción por incumplir la Ley 7/2022 de residuos<br>✅ **Oportunidad:** adelantarnos a la normativa | Desde 2023 la ley obliga a cobrar los envases de plástico y limita las monodosis | Cobrar los envases, cambiar a reutilizables y revisar la normativa cada año |
| 📦 **ODS 12 – Consumo responsable** (Gobernanza) | El stock se controla con agenda y boli y se tiran **[X kg]** de comida a la semana | ⚠️ **Riesgo:** pérdidas económicas y multas por la Ley 1/2025 de desperdicio alimentario<br>✅ **Oportunidad:** ahorrar en compras | Sin datos de stock no se puede decidir qué comprar | Política interna de compras y control de stock con IA |



