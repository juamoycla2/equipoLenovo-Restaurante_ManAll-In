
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

# 🌡️ Ficha de reto: Cambio climático

**Responsable:** Iván

| Campo | Contenido |
|---|---|
| 🏷️ **Reto y tipo** | Cambio climático – **(A) Ambiental** |
| 🍽️ **Relación con nuestra pyme** | La cocina funciona con gas y luz todo el día y las cámaras frigoríficas no se apagan nunca. En las olas de calor de verano, la temperatura de la cocina y el consumo de las cámaras se disparan. |
| 🎯 **Efecto sobre personas o negocio** | 🥗 **Seguridad alimentaria:** si las cámaras no aguantan el calor, se rompe la cadena de frío.<br>💸 **Costes:** la factura de luz y gas sube cada verano. |
| ⚠️ **Riesgo** | Que una cámara falle en plena ola de calor y haya que tirar el género ([X €] de stock), o que algún cocinero sufra un golpe de calor y cause baja. La factura de energía es imprevisible. |
| ✅ **Oportunidad** | Conocer de verdad nuestro consumo energético, reducir uno de los "gastos ocultos" (#3) y diferenciarnos como restaurante comprometido con el clima. |
| 🔗 **Fuente** | Estimación del equipo a partir de las facturas de luz y gas de meses anteriores. |

### 💬 Revisión cruzada
- 👍 **Una cosa buena:** Buena explicación de todos los puntos.
- 🔧 **Una mejora:** Buscar una fuente externa para contrastar datos.

---

# 🍞 Ficha de reto: Pobreza

**Responsable:** Iván

| Campo | Contenido |
|---|---|
| 🏷️ **Reto y tipo** | Pobreza – **(S) Social** |
| 🍽️ **Relación con nuestra pyme** | Parte de nuestros clientes ha reducido su gasto por la subida de precios y pide platos más baratos o sale menos. Además, al final del día sobra comida que acaba en la basura ([X kg] a la semana). |
| 🎯 **Efecto sobre personas o negocio** | 💸 **Costes y productividad:** baja el ticket medio y la comida que se tira es dinero perdido.<br>🥗 **Seguridad alimentaria:** hay comida en buen estado que no llega a quien la necesita. |
| ⚠️ **Riesgo** | Perder clientela si los precios suben más y seguir tirando comida comprada ([X €] al mes). Incumplir la ley de desperdicio alimentario puede acabar en sanción. |
| ✅ **Oportunidad** | Fidelizar a la clientela con menos poder adquisitivo y aprovechar mejor el stock. |
| 🔗 **Fuente** | Estimación del equipo (ventas por plato y registro de comida). Normativa: Ley 1/2025 de prevención de las pérdidas y el desperdicio alimentario. |

### 💬 Revisión cruzada
- 👍 **Una cosa buena:** Gran explicación sobre cómo afectaría a nuestro negocio.
- 🔧 **Una mejora:** Explorar más a fondo la oportunidad generada.


# ♻️ Ficha de reto · Agotamiento de recursos (A)

**Responsable:** Gorka Senent Gómez

| Campo | Contenido |
|---|---|
| 🏷️ **Reto y tipo** | Agotamiento de recursos – **(A) Ambiental** |
| 🍽️ **Relación con nuestra pyme** | El agotamiento de recursos afecta directamente a nuestra pyme: si escasean recursos como los envases de un solo uso, los productos se encarecen, y la subida de precios conllevaría una bajada de clientela. |
| 🎯 **Efecto sobre personas o negocio** | 💸 **Costes:** aumento de los costes y bajada de clientes. |
| ⚠️ **Riesgo** | Todos los gastos suben, es más probable que los clientes no vengan y los ingresos bajan. |
| ✅ **Oportunidad** | Es el momento ideal para maximizar la sostenibilidad dentro del local, contaminando y gastando lo menos posible. |
| 🔗 **Fuente** |  |

### 💬 Revisión cruzada
- 👍 **Una cosa buena:** Muy bien argumentado.
- 🔧 **Una mejora:** No hay fuente.

---

# ⚖️ Ficha de Reto · Desigualdad (S)

**Responsable:** Gorka Senent Gómez

| Campo | Contenido |
|---|---|
| 🏷️ **Reto y tipo** | Desigualdad – **(S) Social** |
| 🍽️ **Relación con nuestra pyme** | La desigualdad dentro de nuestra pyme, a nivel social y entre trabajadores, provocaría enfado, malestar y mala reputación para nuestro local. |
| 🎯 **Efecto sobre personas o negocio** | 👥 **Productividad:** malestar entre los trabajadores del local. |
| ⚠️ **Riesgo** | Mala reputación de nuestra pyme. |
| ✅ **Oportunidad** |  |
| 🔗 **Fuente** |  |

### 💬 Revisión cruzada
- 👍 **Una cosa buena:** Buena redacción en el apartado de relación.
- 🔧 **Una mejora:** No hay oportunidad ni fuente.




# 🐟 Ficha de Reto · Pérdida de biodiversidad (A)

**Responsable:** *Raúl*

| Campo | Contenido |
|---|---|
| 🏷️ **Reto y tipo** | Pérdida de biodiversidad – **(A) Ambiental** |
| 🍽️ **Relación con nuestra pyme** | Evitar la compra de especies sobreexplotadas, comprar pescado de pesca sostenible y evitar el uso de plásticos que puedan llegar al mar. |
| 🎯 **Efecto sobre personas o negocio** | 🌊 Evitar la pérdida de especies por la sobrepesca o por los plásticos que las envenenan, y con ello la pérdida irreversible de especies y el desequilibrio de los ecosistemas. |
| ⚠️ **Riesgo** | Subida de precio de los platos con productos del mar sostenibles, que son más caros, y posible rechazo de los clientes. |
| ✅ **Oportunidad** | Concienciar y no formar parte del consumo de especies sobreexplotadas, y atraer a clientes con conciencia sostenible. |
| 🔗 **Fuente** |  |

---

# 🌍 Ficha de Reto · Desplazamiento y migración (S)

**Responsable:** *Raul*

| Campo | Contenido |
|---|---|
| 🏷️ **Reto y tipo** | Desplazamiento y migración – **(S) Social** |
| 🍽️ **Relación con nuestra pyme** | Contratamos trabajadores (cocineros, camareros y personal de limpieza) de diferentes países y etnias. Esto puede atraer a personas de otros países o regiones que buscan oportunidades de empleo. |
| 🎯 **Efecto sobre personas o negocio** | 🤝 Fomenta la migración legal y sostenible y ayuda a familias que buscan una vida mejor fuera de su país. |
| ⚠️ **Riesgo** | Que haya explotación laboral, discriminación o desigualdad entre trabajadores de diferentes nacionalidades, o que no se respeten sus derechos y condiciones de trabajo. |
| ✅ **Oportunidad** | Un ambiente multicultural donde los trabajadores compartan conocimientos y tradiciones, con empleo digno, igualdad de oportunidades e integración social para personas migrantes. |
| 🔗 **Fuente** |  |


# 🛢️ Ficha de Reto · Contaminación (A)

**Responsable:** *Juan*

| Campo | Contenido |
|---|---|
| 🏷️ **Reto y tipo** | Contaminación – **(A) Ambiental** |
| 🍽️ **Relación con nuestra pyme** | Aceite usado y desechos de comida. |
| 🎯 **Efecto sobre personas o negocio** | 💸 **Costes:** tirar el aceite en un sitio indebido es ilegal y conlleva multa. |
| ⚠️ **Riesgo** | Gastos de reciclaje para la empresa. |
| ✅ **Oportunidad** | Colaborar con el medio ambiente. |
| 🔗 **Fuente** | Legislación. |

### 💬 Revisión cruzada
- 👍 **Una cosa buena:** Muy directo, no se enrolla 
- 🔧 **Una mejora:** Demasiado génerico

---

# 🚫 Ficha de Reto · Discriminación y exclusión (S)

**Responsable:** *Juan*

| Campo | Contenido |
|---|---|
| 🏷️ **Reto y tipo** | Discriminación y exclusión – **(S) Social** |
| 🍽️ **Relación con nuestra pyme** | Entre empleados. |
| 🎯 **Efecto sobre personas o negocio** | 👥 Desigualdad en el trato a las personas. |
| ⚠️ **Riesgo** | Mala fama del local. |
| ✅ **Oportunidad** | Ser majos. |
| 🔗 **Fuente** | Sentido común. |

### 💬 Revisión cruzada
- 👍 **Una cosa buena:** Muy directo, no se enrolla 
- 🔧 **Una mejora:** Demasiado génerico


## 📊 Pieza 5 · Indicadores y primeras medidas

| Dim. | Reto | Medida | Quién | Con qué | Indicador |
|:---:|---|---|---|---|---|
| 🌱 **A** | Agotamiento de recursos | Seguir con indicadores de gasto eléctrico y de agua cuánto podemos ahorrar cada mes | Gorka | Tiempo y herramientas | Consumo de luz (kWh/mes) y de agua (m³/mes) según la factura |
| 🤝 **S** | Discriminación y exclusión | Asegurar que ningún empleado sea tratado de forma injusta en el horario laboral ni en el contrato | Gorka | Tiempo | % de trabajadores satisfechos con sus condiciones laborales (encuesta) |
| 🏛️🌱 **G / A** | Producción y consumo responsable | Con software, el cliente podrá elegir la cantidad exacta de cada alimento. Usar plástico 100 % reciclado y en poca cantidad | Juan | Tiempo y herramientas | Kg de comida desperdiciada y kg de plástico usado |


## 🏁 Conclusión del Sprint 2

### ✅ Lo positivo

> Pese a la carga de trabajo y al cansancio, hemos sacado adelante el proyecto y **entregado todo lo necesario a tiempo**, sin dejar apenas deuda para el siguiente sprint.

### 🔧 Lo que hay que mejorar

> Donde más hemos fallado es en la **organización**:
> - 📁 Las carpetas de OneDrive
> - 🗂️ Las tarjetas de GitHub
> - 👥 El seguimiento de quién hace cada cosa y qué falta para las siguientes entregas

### 🎯 Decisión para el Sprint 3

| Qué | Quién | Cómo |
|---|---|---|
| Seguimiento más cercano de lo que hace cada miembro del equipo | 🧭 Juan (Scrum Master) | **Regla:** no se empieza ninguna tarea sin crear antes su tarjeta y comunicarlo al resto del equipo |

---

