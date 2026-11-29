# Turcos Silva - Inventario

Sistema web de inventario y producción para la panadería familiar Turcos Silva. Código en el [repositorio](https://github.com/Diexpxd/turcos-silva-inventario).

## Descripción

Aplicación web que corre en la PC del local y se usa desde el navegador. Controla los insumos (harina, azúcar, huevo, etc.), sus compras y mermas, las recetas por tanda y la producción del día. Al cerrar el día se capturan las ventas y se calcula el sobrante. Con eso el dueño ve qué se gastó, cuánto costó la merma y qué hay que comprar a cada proveedor, y puede exportarlo a Excel.

Tiene dos roles:

- **Empleado:** registra entradas, mermas, producción y ventas del día, y consulta existencias.
- **Dueño:** además administra usuarios, catálogo, recetas, conteo físico, reportes, bitácora y respaldos.

## Problema

El inventario de la panadería se llevaba de memoria y en papel. Eso causaba:

- Insumos que se acababan a media producción porque nadie sabía cuánto quedaba.
- Merma sin registrar: no se sabía cuánto se perdía ni cuánto costaba.
- Compras por intuición, sin una lista por proveedor.
- Sin datos de cuánto pan se producía, se vendía y sobraba cada día.

## Solución

Un sistema sencillo, en español y pensado para usarse en el mostrador:

- **Existencias en tiempo real:** cada entrada, merma, producción o ajuste es un movimiento; la existencia solo cambia por movimientos.
- **Recetas por tanda:** al registrar la producción se descuentan los insumos de la receta, todo en una sola transacción. Si falta algo, no se descuenta nada y se avisa qué falta.
- **Unidades:** se captura en kg, g, l, ml o piezas y se guarda en la unidad base del insumo.
- **Cierre del día:** ventas por producto y sobrante = producido − vendido.
- **Avisos y compras:** insumos en su mínimo o debajo, y lista de compras agrupada por proveedor.
- **Reportes:** consumo de insumos, producción y ventas, y merma con su costo, por rango de fechas y en Excel.
- **Seguridad:** usuarios con rol, bloqueo de 10 minutos tras 5 intentos fallidos, cierre de sesión a los 15 minutos sin uso y bitácora de quién hizo qué.
- **Respaldos:** automáticos cada noche, copia a Google Drive y restauración desde la app.

## Arquitectura

![Diagrama de arquitectura](https://github.com/Diexpxd/turcos-silva-inventario/blob/develop/docs/arquitectura.png?raw=true)

Monolito Spring Boot en capas:

| Capa | Paquete | Qué hace |
|---|---|---|
| Presentación | `web` + `templates` (Thymeleaf) | Controladores MVC y pantallas HTML |
| Seguridad | `config.SeguridadConfig` | Spring Security: login, roles y rutas solo del dueño |
| Negocio | `service` | Reglas: movimientos, producción, ventas, reportes, respaldos |
| Dominio | `model` | Entidades JPA (`Insumo`, `Movimiento`, `Producto`, `Venta`, …) |
| Datos | `repository` | Spring Data JPA sobre MySQL (H2 en pruebas y demo) |

## Requisitos

| Componente | Versión | Para qué |
|---|---|---|
| Java (JDK o JRE) | **21** | Correr la aplicación; para compilar hace falta el JDK |
| MySQL Server | 8.0 o superior | Base de datos en producción |
| Cliente de MySQL (`mysqldump`, `mysql`) | el de tu servidor | Respaldos y restauración |
| Maven | incluido (`./mvnw`) | Compilar y probar; no hay que instalarlo |
| Navegador | Chrome, Edge o Firefox recientes | Usar el sistema |
| Google Drive para escritorio | opcional | Copia de respaldos en la nube |

Servidor: cualquier PC con Windows 10/11 o Linux, 4 GB de RAM y 1 GB libre en disco. Dependencias principales (las baja Maven): Spring Boot 4.1 (Web MVC, Data JPA, Security, Thymeleaf, Validation), Thymeleaf Extras Spring Security, MySQL Connector/J, H2 y Apache POI 5.4.

## Páginas de esta wiki

- [Instalación](Instalacion): desarrollo, pruebas manuales y producción
- [Configuración](Configuracion): variables de entorno y perfiles
- [Manual del usuario](Manual-del-usuario): empleado
- [Manual del administrador](Manual-del-administrador): dueño
- [Contribuir](Contribuir): ramas, pull requests y versiones
- [Roadmap](Roadmap)
