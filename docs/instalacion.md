# Instalación

## Requisitos

- Git
- Un navegador web moderno
- MySQL o MariaDB (solo para cargar el esquema de la base de datos)

## 1. Obtener el código

```bash
git clone https://github.com/DanielAlvAlf/PulseRig.git
cd PulseRig
```

## 2. Ver la web

El sitio es HTML, CSS y JavaScript, así que no necesita compilación. Se puede abrir `index.html` directamente en el navegador, o servirlo en local:

```bash
python3 -m http.server 8000
```

Después se abre `http://localhost:8000` en el navegador.

## 3. Cargar la base de datos

El esquema está en el archivo `pulserig.sql`:

```bash
mysql -u root -p < pulserig.sql
```

## Estructura del proyecto

| Ruta | Contenido |
|---|---|
| `index.html` | Página de inicio |
| `pages/` | Resto de páginas (equipos, almacén, outlet, estadísticas, login, registro) |
| `css/` | Hojas de estilo |
| `js/` | Scripts JavaScript |
| `img/` | Imágenes |
| `pulserig.sql` | Esquema de la base de datos MySQL |