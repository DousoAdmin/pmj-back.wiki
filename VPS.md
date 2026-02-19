# Comandos usuario
## Reiniciar el server
`sudo reboot`
## Comando actualizar el server
`sudo apt update`
## Aplcar actualizaciones
`sudo apt upgrade`
## Crear usuario
`sudo add **user**`
## Permisos Admin
`sudo usermod -aG sudo **user**`
## Validar grupo
`groups **user**`
# Configuración SSH (Pendiente Mejía)
# Configuración firewall (Pendiente Mejía)
# Configuración Fail2ban (Pendiente Mejía)
# Configuración inicial docker (Pendiente Mejía)
# Configuración inicial traefik (Proxy) (Pendiente Mejía)

## 📁 Estructura General

    /
    ├── /etc/                        # Configuración del sistema (SSH, servicios, etc.)
    │
    ├── /home/
    │   └── mejia/
    │       └── .ssh/               # Claves SSH del usuario del VPS
    │
    ├── /srv/                       # Todo lo que corre como servicio
    │
    │   ├── proxy/                  # Reverse Proxy (Traefik)
    │   │   └── docker-compose.yml
    │   │
    │   ├── stacks/                 # Proyectos independientes
    │   │   ├── apiPMJ/
    │   │   │   ├── app/            # Código clonado desde GitHub
    │   │   │   ├── docker-compose.yml
    │   │   │   ├── .env            # Variables de entorno de producción (NO versionado)
    │   │   │   └── logs/           # (Opcional) logs del servicio
    │   │   │
    │   │   ├── cliente2-api/
    │   │   │   ├── app/
    │   │   │   ├── docker-compose.yml
    │   │   │   └── .env
    │   │   │
    │   │   └── ...
    │   │
    │   ├── games/
    │   │   └── hytale/
    │   │       ├── docker-compose.yml
    │   │       └── .env
    │   │
    │   ├── scripts/                # Automatización
    │   │   ├── deploy.sh
    │   │   ├── backup.sh
    │   │   └── init-server.sh
    │   │
    │   └── backups/                # Backups locales
    │
    └── /var/                       # Logs del sistema

------------------------------------------------------------------------

# Stacks
## Acceder proyectos
`cd /srv/stacks/apiPMJ`
### Verificar el estado del contenedor
`docker compose ps`
Up: indica que está arriba
Restarting: Está tratando de levantar pero no lo logra
### Ejemplo
 │ NAME           IMAGE        COMMAND                  SERVICE   CREATED          STATUS          PORTS

 │ apipmj-api-1   apipmj-api   "uvicorn main:app --…"   api       21 minutes ago   Up 21 minutes

------------------------------------------------------------------------

### Bajar el servicio docker
`docker compose down`

### Levantar el proyecto
`docker compose up -d`
