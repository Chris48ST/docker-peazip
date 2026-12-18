# docker-peazip

### Solución de software de compresión y descompresión para sistemas NAS sin interfaz gráfica

### [Dirección de Docker Hub](https://hub.docker.com/r/lekspi48/peazip)
### [Dirección de GitHub](https://github.com/Chris48ST/docker-peazip)

## Ejecución
```bash
docker run -d \
    --name=peazip \
    --restart=unless-stopped \
    --security-opt seccomp=unconfined \ # opcional
    -p 3000:3000 \
    -p 3001:3001 \
    -v /config:/config \
    -e PUID=1000 \
    -e PGID=1000 \
    -e TZ=Europe/Madrid \
    -e CUSTOM_PORT=3000 \
    -e CUSTOM_HTTPS_PORT=3001 \
    -e CUSTOM_USER=user \
    -e PASSWORD=pw \
    -e START_DOCKER=false \
    -e LC_ALL=es_ES.UTF-8 \
    lekspi48/peazip:latest
```
Puerto HTTP (valor por defecto)  
`-e CUSTOM_PORT=3000`  
Puerto HTTPS (valor por defecto)  
`-e CUSTOM_HTTPS_PORT=3001`

Usuario de inicio de sesión  
`-e CUSTOM_USER=user`  
Contraseña de inicio de sesión  
`-e PASSWORD=pw`  
**¡Por favor, cambia el usuario y la contraseña lo antes posible!**

Si experimentas problemas de compatibilidad (como que la interfaz gráfica no arranque), puedes probar añadiendo la siguiente opción:  
`--security-opt seccomp=unconfined`

Añade las siguientes variables de entorno para habilitar el soporte de idiomas adicionales (como chino/CJK):  
`-e DOCKER_MODS=linuxserver/mods:universal-package-install`  
`-e INSTALL_PACKAGES=fonts-noto-cjk`

Añade las siguientes variables de entorno para habilitar la aceleración por hardware:  
`--device /dev/dri:/dev/dri`  
`-e DRINODE=/dev/dri/renderD128`

Deshabilitar Docker-in-Docker:  
`-e START_DOCKER=false`

Para ver más opciones, visita <https://github.com/linuxserver/docker-baseimage-kasmvnc?tab=readme-ov-file#options>

---
*Créditos: este proyecto es un fork basado en el repositorio original [1lkei/docker-peazip](https://github.com/1lkei/docker-peazip).*
