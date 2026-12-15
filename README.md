Autor
Estudiante: William Raúl Gomel Vilca.
-**ingeniero:**rene choqquetinco
Carrera: Arquitectura de Plataforma y Servicios de Información — I.E.S.T.P. Santa Lucía
Proyecto: Sistema Web de Inventario “inventario_techis”
Sistema de Inventario — Juguetería Techis (`inventario\_techis`)
Sistema web desarrollado en PHP y MariaDB / MySQL para la gestión integral de inventario, catálogo de productos, control de Kardex y registro de ventas con pagos en efectivo y Yape de Juguetería Techis.
---
Características Principales
Gestión de Productos: Registro, edición, control de estados (`activo`/`inactivo`), precios de costo/venta, ubicación física en almacén (`MERCADO`, estantes) y carga de fotografías en `uploads/productos/`.
Categorías y Proveedores: Organización del catálogo por líneas de juguetes (maquinaria pesada, vehículos de metal, carritos a escala, muñecas, juegos de mesa) y directorio de proveedores con RUC y datos de contacto.
Control de Movimientos y Kardex: Registro detallado de operaciones (`entrada`, `salida`, `devolucion`, `ajuste`) con cálculo automático de `stock\_anterior` y `stock\_nuevo`, aplicación de descuentos y trazabilidad de comprobantes.
Integración con Yape: Soporte para pagos digitales mediante código QR configurado en tienda (`uploads/qr/`) y registro del número de operación (`nro\_operacion\_yape`).
Seguridad y Configuración: Acceso mediante autenticación de usuarios con contraseñas cifradas (`password\_hash` con `bcrypt`) y panel de configuración de datos comerciales de la tienda.
---
Tecnologías Utilizadas
Backend: PHP 8.x (XAMPP)
Base de Datos: MariaDB 10.4.32 (Motor InnoDB, cotejamiento `utf8mb4\_unicode\_ci`)
Frontend: HTML5, CSS3, JavaScript
Herramientas de Desarrollo: Sublime Text, HeidiSQL 12.17
---
Estructura del Proyecto
```text
sistema\_inventario\_techis\_v5/
├── config/                 # Archivos de conexión a la base de datos
├── models/                 # Modelos y lógica de consultas SQL
├── sql/                    # Scripts de estructura y respaldo de la BD
├── uploads/
│   ├── productos/          # Fotografías de los juguetes y logo de tienda
│   └── qr/                 # Imagen del código QR de Yape
├── views/                  # Vistas de los módulos del sistema
├── index.php               # Panel principal (Dashboard y navegación)
├── login.php               # Inicio de sesión del sistema
├── logout.php              # Cierre de sesión
└── README.md               # Documentación del proyecto
```
---
Estructura de la Base de Datos (`sistema\_inventario\_techis`)
El esquema relacional consta de 6 tablas con integridad referencial activa:
`categorias`: Clasificación de los productos (`id\_categoria`, `nombre`, `descripcion`).
`proveedores`: Registro de abastecedores (`id\_proveedor`, `ruc`, `razon\_social`, `telefono`, `correo`, `estado`).
`productos`: Catálogo general (`id\_producto`, `codigo`, `nombre`, `foto`, `id\_categoria`, `id\_proveedor`, `ubicacion\_almacen`, `costo\_unitario`, `precio\_venta`, `stock\_actual`, `stock\_minimo`, `estado`).
`movimientos\_inventario`: Historial de Kardex y ventas (`id\_movimiento`, `fecha`, `id\_producto`, `tipo\_movimiento`, `cantidad`, `stock\_anterior`, `stock\_nuevo`, `precio\_unitario`, `descuento`, `total\_neto`, `metodo\_pago`, `nro\_operacion\_yape`, `documento\_ref`, `motivo`).
`configuracion\_tienda`: Parámetros del negocio y cuenta Yape (`id\_config`, `nombre\_tienda`, `titular\_yape`, `celular\_yape`, `qr\_yape`).
`usuarios`: Control de acceso (`id\_usuario`, `nombre`, `usuario`, `password\_hash`, `estado`).
---
Instalación y Ejecución en Local (XAMPP)
Clonar o copiar el proyecto:
Ubica la carpeta del sistema dentro del directorio público de XAMPP:
```text
   C:\\xampp\\htdocs\\sistema\_inventario\_techis\_v5\\
   ```
Iniciar servicios:
Abre el panel de control de XAMPP e inicia los módulos Apache y MySQL.
Importar la base de datos:
Abre HeidiSQL o phpMyAdmin (`http://localhost/phpmyadmin`).
Crea la base de datos `sistema\_inventario\_techis` (o ejecuta directamente el archivo `.sql` incluido en la carpeta `sql/`).
Verificar conexión:
Revisa en la carpeta `config/` que las credenciales coincidan con tu entorno local:
Host: `127.0.0.1` o `localhost`
Usuario: `techis`
Contraseña: (123456)
Base de datos: sistema_inventario_techis
Abrir en el navegador:
Ingresa a:
```text
   http://localhost/inventario\_techis 
   ```
---
