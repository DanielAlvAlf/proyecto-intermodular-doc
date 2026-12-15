# Arquitectura

## Visión general

PulseRig se organiza en tres capas:

| Capa | Tecnología | Estado |
|---|---|---|
| Cliente (navegador) | HTML5, CSS3 y JavaScript | Realizada |
| Servidor (lógica de negocio) | Por definir | Pendiente, fuera del alcance actual |
| Base de datos | MySQL 8 | Esquema realizado |

![Arquitectura y modelo de datos de PulseRig](img/arquitectura.png)

## Estructura del repositorio

```text
PulseRig/
├── index.html
├── pages/        # equipos, almacén, outlet, estadísticas, login, registro, perfil público
├── css/          # hojas de estilo
├── js/           # scripts
├── img/          # imágenes
└── pulserig.sql  # esquema de la base de datos
```

## Modelo de datos

La base de datos se llama `pulserig` y usa MySQL 8 con codificación `utf8mb4_unicode_ci`. Tiene 8 tablas:

| Tabla | Función |
|---|---|
| `usuarios` | Cuentas de usuario (email único y contraseña en forma de hash) |
| `equipos` | Equipos de cada usuario: torres, portátiles, servidores |
| `componentes` | Piezas, instaladas en un equipo o guardadas en el almacén |
| `mantenimientos` | Historial de mantenimiento de equipos y piezas |
| `temperaturas` | Lecturas de temperatura de CPU y GPU, en reposo o en carga |
| `health_scores` | Evolución de la puntuación de salud de cada equipo |
| `catalogo_componentes` | Catálogo de piezas con precio orientativo |
| `outlet_anuncios` | Anuncios de venta de componentes |

## Relaciones principales

- Un **usuario** tiene muchos **equipos** y muchos **componentes**.
- Un **equipo** tiene muchos **componentes**, **mantenimientos**, **temperaturas** y **health scores**.
- Un **componente** puede publicarse en el **Outlet** mediante un anuncio.
- Al borrar un usuario se borran en cascada sus equipos, componentes y anuncios. Al borrar un equipo, sus componentes no se eliminan: quedan sin equipo asignado, es decir, en el almacén.