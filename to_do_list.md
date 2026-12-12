# To do list APP DE DISTRIBUCIÓN DE AGUA
---
**Tener mi ventana principal de entrada de la vente de agua**
**mi-app-agua**
├── index.html              # Pantalla de inicio / Login (Frame 1)
├── cliente/
│   ├── catalogo.html       # Selección de botellones/tiendas
│   └── seguimiento.html    # Estado del pedido en curso
├── repartidor/
│   └── rutas.html          # Lista de entregas asignadas
├── despacho/
│   └── panel.html          # Gestión de inventario y pedidos entrantes
├── css/
│   ├── variables.css       # Colores, fuentes y tamaños base de Figma
│   └── estilos.css         # Reglas de layout y componentes (botones, tarjetas)
├── js/
│   └── app.js              # Lógica de interacción y conexión con el backend
└── assets/
    ├── icons/              # Archivos .svg exportados de Figma
    └── img/           # Imágenes .png / .webp exportadas de Figma

** css/
├── tokens.css              # Colores, tipografías, radios y espaciados base
├── atoms/
│   ├── buttons.css
│   └── badges.css
├── molecules/
│   ├── quantity-selector.css
│   └── status-pill.css
├── organisms/
│   ├── order-card.css
│   └── navbar.css
└── templates/
    └── role-layout.css
**
App_DistribucionAgua/
├── index.html              # Aquí puedes trabajar Splash / Acceso o entrada principal
├── cliente/
│   ├── inicio.html         # Tu Frame 3 (Dashboard / Home del cliente)
│   ├── catalogo.html       # Pedir botellón / solicitar cisterna
│   └── seguimiento.html    # Estado del pedido
├── repartidor/
│   └── rutas.html          # Entregas asignadas
├── despacho/
│   └── panel.html          # Inventario y pedidos entrantes
├── css/
│   ├── tokens.css          # Colores (#0284C7, #06B6D4, #16A34A, #DC2626...), fuentes y radios
│   ├── atoms/
│   │   ├── buttons.css
│   │   ├── inputs.css
│   │   └── badges.css
│   ├── molecules/
│   │   ├── profile-selector.css
│   │   └── quantity-selector.css
│   ├── organisms/
│   │   ├── navbar.css
│   │   └── order-card.css
│   └── templates/
│       └── mobile-layout.css
├── js/
│   └── app.js
├── assets/
│   ├── icons/
│   └── img/
├── README.md
├── to_do_list.md
└── backend/
    └── app_distribucio_de_agua.py
##Ruta de app
**
App_DistribucionAgua/
├── index.html                  # Entrada principal (Splash + Acceso / Login)
├── cliente/
│   ├── inicio.html             # Home / Dashboard del cliente[cite: 1, 4]
│   ├── catalogo.html           # Compra/recarga de botellones o cisterna[cite: 4, 5]
│   └── seguimiento.html        # Estado y avance del pedido[cite: 5]
├── repartidor/
│   └── rutas.html              # Entregas asignadas y rutas[cite: 3, 5]
├── despacho/
│   └── panel.html              # Control de pedidos y stock de despacho[cite: 5]
├── css/
│   ├── tokens.css              # Colores, tipografía, radios y medidas base
│   ├── atoms/
│   │   ├── buttons.css         # Botones (52px alto, 12px radio, primario/secundario)[cite: 3, 5]
│   │   ├── inputs.css          # Campos de entrada (48px alto, 12px radio)[cite: 3]
│   │   └── badges.css          # Estados ("Pagado" / "Saldo pendiente")[cite: 1, 5]
│   ├── molecules/
│   │   ├── profile-selector.css# Selector Comprador vs. Distribuidor/Repartidor[cite: 3]
│   │   └── quantity-selector.css# Control de cantidades[cite: 5]
│   ├── organisms/
│   │   ├── navbar.css          # Barra de navegación inferior / superior[cite: 4, 5]
│   │   └── order-card.css      # Tarjeta de pedido o saldo[cite: 4, 5]
│   └── templates/
│       └── mobile-layout.css   # Contenedor base móvil (393px de referencia)[cite: 1, 3]
├── js/
│   └── app.js                  # Navegación, estados y lógica de interfaz[cite: 5]
├── assets/
│   ├── icons/                  # Iconos SVG / exportados de Figma[cite: 4, 5]
│   └── img/                    # Logos, gota/botellón e imágenes[cite: 1, 2, 3, 5]
├── backend/
│   └── app_distribucion_de_agua.py # Tu script Python separado del frontend
├── README.md
├── to_do_list.md[cite: 5, 6]
└── requirement.txt[cite: 5, 6] 
**