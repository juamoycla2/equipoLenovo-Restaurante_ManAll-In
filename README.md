# Descripción de la pyme

## 🍽️ Sobre ManAll-In fs

**ManAll-In** es una pyme de hostelería: un restaurante con servicio en sala, reservas y comida para llevar. Hoy trabaja de forma casi manual (agenda, boli y comandas que se cantan en cocina), lo que hace los trámites lentos y genera gastos ocultos.

🎯 **Objetivo:** digitalizar el negocio con carta QR, pedidos online, gestión de stock e IoT en cocina para atender mejor y reducir costes.

## Equipo y roles (PO, Scrum Master, Equipo de Desarrollo)

# 💻 Equipo Lenovo

| Rol | Integrante |
|---|---|
| 🎯 **Product Owner** | Raúl |
| 🧭 **Scrum Master** | Juan |
| 🛠️ **Equipo de desarrollo** | Gorka, Iván |


## 🏗️ Situación actual: arquitectura IT/OT (#2) + plano de la sala (#5)

### 🖥️ Clasificación IT
- 📦 Software de gestión de stock
- 🌐 Página web
- 🛵 Gestión de pedidos / para llevar

### ⚙️ Clasificación OT
- 📱 Carta QR
- 🍳 VLAN OT de cocina
- 🔌 VLAN Operativa


## Punto de dolor (#3)

## 🔥 Puntos de dolor (#3)

| Tipo | Problema | Detalle |
|---|---|---|
| 🎧 **Soporte** | Atención al cliente mejorable | No es mala, pero se puede agilizar con app y QR |
| ⏱️ **Productividad** | Herramientas ineficientes | Agenda y boli; hay que esperar a que se cante la comanda en cocina |
| 🔄 **Proceso** | Trámites lentos | — |
| 💸 **Financieros** | Gastos ocultos | — |

## Tecnologías habilitadoras: IoT, 5G, Blockchain, Robótica, RV/RA

 ## 1. Qué es y qué problema resuelve 
Es una tecnología que permite una rápida comunicación atraves de las tecnologías dentro del local 
 
## 2. Mejora que aporta 
Mejora muchísimo la experiencia del cliente y ayuda a la mejor comunicación entre tecnológias del local consumes 
 
## 3. ¿IT, OT o ambos? ¿Por qué? 
Es una mejora tanto IT como OT ya que si, mejora la conectividad, pero mejora todas las maquinarias del local 

 
## 4. Riesgo o límite 
El coste no es elevado, el de un router y una suscripción a una compañía de teléfono 

BLOKCHAIN
## 1. Qué es y qué problema resuelve 
Permite de forma automatizada llevar registro del inventario del local sin necesidad de contarlo a mano 

## 2. Mejora que aporta 
Mejora drásticamente la eficiencia a la hora de hacer inventario 

## 3. Nuevo servicio o mercado que abre 
Hace que sea más fácil saber cuándo hacer un pedido y que productos pedir 
 
## 4. ¿IT, OT o ambos? ¿Por qué? 
Es una mejora IT ya que se basa en controlador los datos de la empresa 
 
## 5. Riesgo o límite 
El coste no es bajo, ya que hay que digitalizar casi toda la forma de trabajar del restaurante y hay que explicar a los trabajadores como funciona

## ☁️ Cloud: dónde vive el sistema (#14)

### 🎯 Decisión inicial: modelo **SaaS** (Software as a Service)

En la primera fase, el sistema de ManAll-In funcionará con **soluciones SaaS** en la nube: herramientas ya hechas que se contratan por suscripción y se usan desde el navegador o una app, sin montar ni mantener servidores propios.

### 🤔 ¿Por qué SaaS y no IaaS / PaaS?

| Criterio | ☁️ SaaS | 🧱 PaaS | 🖥️ IaaS |
|---|---|---|---|
| 💸 **Coste inicial** | Bajo (cuota mensual) | Medio | Alto |
| 🛠️ **Mantenimiento** | Lo hace el proveedor | Compartido | Lo hacemos nosotros |
| ⏱️ **Puesta en marcha** | Días | Semanas | Meses |
| 👨‍💻 **Conocimientos técnicos** | Mínimos | Programación | Sistemas y redes |
| 📈 **Escalabilidad** | Cambiar de plan | Alta | Total |

### ✅ Justificación

- 🍽️ **Somos un restaurante, no una empresa de software.** El objetivo es servir mejor, no administrar servidores.
- 💸 **Atacamos los gastos ocultos (#3).** Pagamos una cuota fija y predecible, sin comprar hardware ni contratar a nadie de sistemas.
- ⚡ **Resultados inmediatos.** El TPV, la carta QR, los pedidos para llevar y el stock pueden funcionar en pocos días y sustituir enseguida la agenda y el boli.
- 👩‍🍳 **Fácil para el personal.** Son interfaces sencillas que ya se usan en otros restaurantes, así que hace falta poca formación.
- 🔒 **Seguridad y copias de seguridad incluidas.** El proveedor protege los datos de los clientes (reservas: nombre, correo y teléfono) y cumple el RGPD.
- 📱 **Acceso desde cualquier sitio.** Sala, cocina y gerencia ven la misma información en tiempo real desde la tablet o el móvil.

### 🧩 Ejemplos de SaaS a usar

- 🧾 **TPV y comandas:** pedidos que llegan directamente a la pantalla de cocina, sin tener que cantarlos.
- 📱 **Carta QR y pedidos online:** para llevar y pedidos desde la mesa.
- 📦 **Gestión de stock:** inventario e integración con proveedores.
- 📅 **Reservas:** gestión de mesas y clientes.
- 🌐 **Web:** creador de webs con hosting incluido.

### ⚠️ Riesgos y cómo los mitigamos

| Riesgo | Mitigación |
|---|---|
| 🔗 Dependencia del proveedor (*vendor lock-in*) | Elegir herramientas que permitan exportar los datos |
| 📶 Caída de Internet | Router 4G/5G de respaldo (ver IoT/5G) |
| 💰 Coste acumulado de suscripciones | Revisar los planes cada 6 meses |

## IA y mapa de datos (#12, #13)
Mapa Datos restaurante Man-All-In: 
Un mapa de datos es saber de dónde vienen los datos de una empresa y en cuales la empresa ha de ir con cuidado para cumplir el RGPD
En nuestro caso tenemos varios datos que tenemos sobre nuestros clientes sería solo en caso de que hagan una reserva: 
- Nombre 
- Correo Electrónico 
- Número de teléfono 
Los datos que más necesarios son y más vamos a manipular son acerca del inventario. Aquí contamos con todo lo que necesitamos para poder tenerlo automatizado: 
- Cuantos productos hay 
- Cuanto queda de cada producto 
- Numero de los proveedores 
- Cuanto necesitamos de cada producto para cada plato 
- Cuanto se ha gastado en cada día 
También contamos con datos acerca de la sostenibilidad del proyecto: 
- Gasto energético y de agua 

# Dos usos de IA para Man'All-In

## 1. Asistente de recomendación de platos

**Idea:** Cuando el cliente no sepa qué elegir de la carta, la IA le hará unas preguntas breves sobre:

- Qué ha comido en el día de hoy.
- Qué alimentos no le gustan.

Con esas respuestas, la IA le propondrá qué plato o platos de la carta elegir.

## 2. Control inteligente del stock de la nevera

**Idea:** La IA detecta qué alimentos se meten y se sacan de la nevera. Si un alimento se saca y no vuelve a meterse, o si detecta que queda poco, salta una alerta para reponerlo o comprar más porque se está acabando.

---

## Datos que se necesitan

| Propuesta | Dato o recurso necesario |
|---|---|
| **1. Recomendación de platos** | Hacer preguntas al cliente. |
| **2. Control de la nevera** | Una nevera inteligente **o** una cámara situada encima de la nevera, colocada de modo que tenga buena visibilidad. |

## 🔐 8 · Ciberseguridad

| Dato / sistema | Objetivo afectado | Riesgo | Medida |
|---|---|---|---|
| 📇 **Datos de clientes de las reservas** (nombre, correo y teléfono) | 🔒 Confidencialidad | Un correo falso de un «proveedor» roba la contraseña del SaaS de reservas y se filtran los datos de los clientes, lo que puede acabar en una sanción del RGPD | Verificación en dos pasos en el SaaS y formación del personal para reconocer correos de phishing |
| 🧾 **TPV y comandas** (pedidos, cobros, facturas VeriFactu) | ⚡ Disponibilidad | Un *ransomware* o una caída deja el TPV parado en pleno servicio de cena: no se pueden tomar comandas ni cobrar | Copias de seguridad automáticas en la nube (SaaS) más una copia fuera del local probada cada mes, y router 4G/5G de respaldo |
| 🌡️ **Sensores IoT de las cámaras y datos de inventario** | ✏️ Integridad | Un camarero que ya no trabaja aquí sigue teniendo la contraseña, o un sensor sin actualizar es atacado y se modifican las temperaturas o el stock sin que nadie se entere | Permisos mínimos y retirar los accesos el día que alguien se va, actualizar el firmware de los sensores y separar en VLAN la Wi-Fi de clientes y la de sistemas (VLAN OT de cocina) |

## 🏁 Conclusión del Sprint 1

Empezamos el Sprint 1 con una pregunta sencilla: **¿cómo funciona hoy ManAll-In y por qué le cuesta tanto?** La respuesta fue clara: un restaurante que trabaja casi en analógico, con reservas en una agenda, comandas que se cantan en cocina y un stock que nadie controla de verdad.

### 🔍 Qué hemos descubierto

| Área | Lo que encontramos | Lo que proponemos |
|---|---|---|
| 🏗️ **Arquitectura IT/OT** (#2, #5) | Sistemas sin separar y sin conectar | IT (stock, web, pedidos) y OT (carta QR, cocina) en VLAN separadas |
| 🔥 **Puntos de dolor** (#3) | Atención lenta, herramientas ineficientes, trámites lentos y gastos ocultos | Digitalizar comandas, pagos y stock |
| 🗂️ **Mapa de datos** | Datos de clientes, inventario y consumos dispersos o en papel | Centralizarlos y protegerlos (RGPD) |
| 🤖 **IA** | Decisiones "a ojo" en la carta y en las compras | Recomendador de platos y control inteligente de la nevera |
| 📡 **Tecnologías** | — | IoT/5G: coste bajo y gran impacto ✅<br>Blockchain: coste alto para nuestro tamaño ❌ |
| ☁️ **Cloud** (#14) | Sin presupuesto ni personal de sistemas | **SaaS:** pago por uso, puesta en marcha en días y sin mantenimiento |


### 🚀 Mirando al Sprint 2

Con el diagnóstico tecnológico hecho, el siguiente paso es que esa digitalización sea **sostenible**: medir nuestro impacto ambiental, social y de gobernanza (ASG), analizar los retos y empezar a proponer medidas.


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
