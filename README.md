# Suite de Scripts de Administración en Ubuntu
Aquí tienes un README.md completo, claro y listo para guardar en tu carpeta Configuracion_ubuntu/README.md explicando el propósito y funcionamiento de los 6 scripts gestores (administracion.sh, contraseñas.sh, firewall.sh, permisos.sh, propietarios.sh y red.sh).Markdown# Suite de Scripts de Administración en Ubuntu

Conjunto de **6 scripts interactivos en Bash** diseñados para facilitar y automatizar las tareas habituales de administración de sistemas en **Ubuntu Linux** mediante menús cíclicos (`for (( ; ; ))` o `while true`), validación de entradas y confirmaciones en operaciones sensibles.

---

## Estructura del proyecto

```text
Configuracion_ubuntu/
├── README.md
└── src/
    ├── administracion.sh
    ├── contraseñas.sh
    ├── firewall.sh
    ├── permisos.sh
    ├── propietarios.sh
    └── red.sh
Descripción de los scriptsadministracion.sh — Gestión de usuarios y grupos: Permite crear uno o varios usuarios con directorio personal (useradd -m) y grupos (groupadd), eliminar usuarios conservando o borrando su carpeta personal (userdel / userdel -r), añadir o quitar usuarios de grupos (usermod -aG / gpasswd -d), consultar datos de identidad (id) y listar usuarios y grupos con UID/GID >= 1000 (excluyendo 65534) mediante awk sobre /etc/passwd y /etc/group.   contraseñas.sh — Contraseñas y políticas de caducidad: Genera contraseñas aleatorias en formato Hexadecimal o Base64 indicando cantidad y longitud en bytes (openssl rand), permite cambiar (passwd), bloquear (passwd -l), desbloquear (passwd -u) y consultar (passwd -S) claves, y gestiona políticas de caducidad con chage (consulta con -l, expiración inmediata en el próximo inicio de sesión con -d 0 y días máximos de validez con -M), comprobando previamente que el usuario exista (id "$usuario" &>/dev/null).   firewall.sh — Gestor interactivo de firewall UFW: Administra el cortafuegos UFW con confirmaciones previas en acciones críticas (s/n), permitiendo consultar el estado detallado (ufw status verbose), activar o desactivar el servicio (enable / disable), aplicar políticas predeterminadas (default deny incoming y default allow outgoing), permitir o bloquear uno o varios puertos TCP/UDP (allow / deny), autorizar todo el tráfico desde una IP origen (allow from) y recargar reglas (reload).   permisos.sh — Permisos de archivos y directorios: Consulta rutas existentes (ls -ld y opcionalmente ls -la en directorios), modifica permisos en modo octal (por ejemplo 755, 644, 600) o modo simbólico (por ejemplo u+x, g+w, o-r) con opción recursiva (-R) mediante chmod, cambia propietario y/o grupo (chown), y crea archivos o directorios asignando permisos iniciales (touch / mkdir -p y chmod).   propietarios.sh — Gestión de propietarios (usuario y grupo): Muestra el usuario y grupo propietarios actuales (ls -ld) y permite cambiar únicamente el usuario (chown), únicamente el grupo (chgrp) o ambos a la vez (chown usuario:grupo), con soporte recursivo (-R) en directorios y validación previa de existencia de usuario (id) y grupo (getent group).   red.sh — Configuración y diagnóstico de red: Muestra interfaces IPv4, máscaras CIDR y puerta de enlace (ip -brief -4 addr show e ip route show default), añade o elimina una IPv4 secundaria (ip addr add / del), comprueba conectividad mediante ping a 127.0.0.1, gateway y 8.8.8.8, asocia la IP de servidor-empresa en /etc/hosts y verifica su resolución, consulta servidores DNS (resolvectl o /etc/resolv.conf) y resuelve dominios (dig o nslookup), y configura IP estática o restaura DHCP mediante nmcli.   