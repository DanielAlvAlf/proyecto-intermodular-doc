# Uso

## Pantalla de inicio

La página de inicio presenta el proyecto con un plano de un equipo, el monitor de constantes y las funciones principales.

![Página de inicio de PulseRig](img/home.png)

## Páginas de la aplicación

| Página | Archivo | Para qué sirve |
|---|---|---|
| Inicio | `index.html` | Presentación y resumen del estado de los equipos |
| Mis equipos | `pages/equipos.html` | Lista de equipos con su Health Score |
| Almacén | `pages/almacen.html` | Repuestos, piezas retiradas y compras sin instalar |
| Outlet | `pages/outlet.html` | Venta de repuestos con su Health Score real |
| Estadísticas | `pages/estadisticas.html` | Datos globales de los equipos |
| Entrar | `pages/login.html` | Inicio de sesión |
| Registro | `pages/registro.html` | Alta de usuario nuevo |
| Perfil público | `pages/publico.html` | Ejemplo de perfil que puede ver cualquier persona |

## Health Score

Cada equipo recibe una puntuación de 0 a 100 calculada a partir de las temperaturas, los días desde el último mantenimiento y las garantías.

| Puntuación | Estado |
|---|---|
| 70 – 100 | Sano |
| 40 – 69 | Atención |
| 0 – 39 | Crítico |

## Tipos de usuario

| Usuario | Qué puede hacer |
|---|---|
| Visitante | Ver la página de inicio, el Outlet y perfiles públicos |
| Usuario registrado | Registrar equipos y piezas, gestionar su almacén y vender repuestos |

## Casos de uso

1. **Registrar un equipo.** El usuario se registra, entra en *Mis equipos* y añade sus componentes.
2. **Revisar la salud de un equipo.** El usuario consulta el Health Score y detecta si necesita mantenimiento.
3. **Guardar un repuesto.** El usuario anota en el *Almacén* una pieza retirada o una compra sin instalar.
4. **Vender un repuesto.** El usuario publica la pieza en el *Outlet* con su Health Score, para que el comprador vea su historial.