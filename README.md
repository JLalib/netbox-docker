# 📦 NetBox con Docker Compose

![NetBox Logo](https://netbox.readthedocs.io/en/stable/_images/netbox-logo-text.svg)

> **NetBox** es una poderosa herramienta de gestión de infraestructura de centros de datos (DCIM) y gestión de direcciones IP (IPAM). Este repositorio proporciona un `docker-compose.yml` y un `README.md` en español para desplegar NetBox fácilmente usando Docker.

## 📖 Descripción

NetBox es una aplicación de código abierto diseñada para documentar y gestionar infraestructuras de red. Combina funcionalidades de IPAM (Gestión de Direcciones IP) y DCIM (Gestión de Infraestructura de Centros de Datos) en una única plataforma.

Este proyecto simplifica el despliegue de NetBox mediante Docker Compose, incluyendo todas las dependencias necesarias:
- **PostgreSQL** como base de datos
- **Redis** como caché y broker de tareas
- **NetBox** aplicación principal

## 🚀 Características

- ✅ Despliegue sencillo con Docker Compose
- ✅ Persistencia de datos mediante volúmenes Docker
- ✅ Configuración segura con variables de entorno
- ✅ Puerto expuesto: `8000` (accesible vía `http://localhost:8000`)
- ✅ Documentación en español

## 📋 Requisitos del Sistema

- [Docker Engine](https://www.docker.com/get-started) (versión 20.10 o superior)
- [Docker Compose](https://docs.docker.com/compose/) (versión 2.0 o superior)
- Al menos 2 GB de RAM recomendados
- Espacio en disco: 5 GB mínimo

## 🛠️ Instalación

### Paso 1: Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/docker-netbox.git
cd docker-netbox
```

### Paso 2: Copiar el archivo de ejemplo de variables de entorno (opcional)

Si deseas personalizar las contraseñas, crea un archivo `.env` basado en el ejemplo siguiente:

```env
# .env
POSTGRES_PASSWORD=your_secure_password
SECRET_KEY=your_super_secret_key_change_this
```

> **Nota:** Si no se proporciona un archivo `.env`, se usarán valores por defecto (no recomendado para producción).

### Paso 3: Iniciar los contenedores

```bash
docker compose up -d
```

Docker Compose descargará las imágenes necesarias y iniciará los servicios en segundo plano.

### Paso 4: Verificar el despliegue

Espera unos minutos para que los servicios se inicialicen completamente. Luego verifica:

```bash
docker compose ps
```

Deberías ver los tres contenedores (`postgres`, `redis`, `netbox`) en estado `Up`.

### Paso 5: Acceder a NetBox

Abre tu navegador web y visita:

```
http://localhost:8000
```

#### Primera vez de acceso
- **Usuario:** `admin`
- **Contraseña:** `admin` (se recomienda cambiarla inmediatamente después del primer inicio de sesión)

> **Importante:** Las credenciales predeterminadas se establecen mediante variables de entorno. Para cambiar la contraseña del usuario `admin`, modifica la variable `SUPERUSER` en el entorno o crea un superusuario manualmente mediante:
> ```bash
> docker compose exec netbox python /opt/netbox/manage.py createsuperuser
> ```

## 🔧 Configuración

### Variables de entorno disponibles

| Variable | Descripción | Valor por defecto |
|----------|-------------|-------------------|
| `POSTGRES_DB` | Nombre de la base de datos PostgreSQL | `netbox` |
| `POSTGRES_USER` | Usuario de PostgreSQL | `netbox` |
| `POSTGRES_PASSWORD` | Contraseña de PostgreSQL | `secure_password` |
| `SECRET_KEY` | Clave secreta para seguridad de NetBox | `supersecretkeychangeme1234567890` |
| `ALLOWED_HOSTS` | Hosts permitidos (para seguridad) | `*` |
| `SUPERUSER` | Crear superusuario al iniciar (true/false) | `false` |
| `SUPERUSER_PASSWORD` | Contraseña para el superusuario (si `SUPERUSER=true`) | `admin` |

Para personalizar, crea un archivo `.env` en el raíz del proyecto y sobrescribe las variables deseadas.

### Volúmenes de persistencia

Los siguientes volúmenes Docker se utilizan para persistir los datos:

- `postgres_data`: Almacena la base de datos PostgreSQL
- `redis_data`: Almacena los datos de Redis (incluyendo cola de tareas)
- `netbox_data`: Almacena los archivos multimedia subidos a NetBox
- `netbox_reports`: Almacena los reportes generados por NetBox
- `netbox_scripts`: Almacena los scripts personalizados de NetBox

## 📖 Uso básico

Una vez que NetBox está en funcionamiento, puedes:

1. **Crear sitios y ubicaciones** bajo *Organización → Sitios*
2. **Agregar dispositivos** (servidores, switches, routers) a racks
3. **Definir direcciones IP y subredes** bajo *IPAM*
4. **Documentar conexiones** entre puertos de dispositivos
5. **Utilizar el poderoso sistema de búsqueda** para encontrar cualquier objeto rápidamente

## 📋 Mantenimiento

### Ver los logs

```bash
docker compose logs -f netbox
```

### Reiniciar los servicios

```bash
docker compose restart
```

### Actualizar NetBox

```bash
docker compose pull
docker compose up -d
```

### Copia de seguridad de la base de datos

```bash
docker compose exec postgres pg_dump -U netbox netbox > backup.sql
```

### Restaurar la base de datos

```bash
cat backup.sql | docker exec -i $(docker compose ps -q postgres) psql -U netbox netbox
```

## 🛡️ Seguridad

- Cambia la `SECRET_KEY` en producción por un valor aleatorio y seguro.
- Limita `ALLOWED_HOSTS` a los dominios o IP específicas que usarás.
- Considera colocar un proxy inverso (como Nginx o Traefik) con SSL delante de NetBox.
- Actualiza regularmente las imágenes de Docker para obtener parches de seguridad.

## 📚 Recursos adicionales

- [Documentación oficial de NetBox](https://netbox.readthedocs.io/)
- [Repositorio oficial de Docker de NetBox](https://github.com/netbox-community/docker-netbox)
- [Guía de mejores prácticas para NetBox](https://netbox.dev/blog/best-practices/)

## 🙏 Créditos

- Este `docker-compose.yml` y `README.md` fueron generados a partir del tutorial del blog de Genbyte: [Netbox y Docker: El Estándar de Oro para la Documentación de Redes](https://genbyte.blogspot.com/2025/12/netbox-y-docker-el-estandar-de-oro-para.html)
- Diseñado y mantenido por la comunidad de NetBox.
- Icono de NetBox utilizado con permiso conforme a su licencia.

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ve el archivo [LICENSE](LICENSE) para más detalles.

---

🚀 ¡Disfruta documentando tu infraestructura con NetBox y Docker!