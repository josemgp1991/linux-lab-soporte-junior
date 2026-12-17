# Laboratorio Linux — Soporte TI Junior

Laboratorio práctico en Ubuntu 26.04 VM, módulo 2 Linux Overview, Operating Systems Basics Cisco.

## Objetivo
Implementar seguridad básica en Linux y documentar evidencia de soporte: shell, archivos, permisos, enlaces, servicios, puertos, logs, procesos, paquetes y GUI.

## Bloques realizados
1. Terminal y archivos: pwd, whoami, hostname, mkdir, cd, echo, ls, cat, grep.
2. Permisos y enlaces: chmod 640, hard link mismo inode, symlink, lectura dueño/grupo/otros.
3. Servicios y red: ip, ss -tulpn, systemctl, curl localhost puerto 80 sin servidor web.
4. Logs: journalctl, systemd-resolved DNS degradado, diferencia daemon vs log.
5. Host: file, sha256sum, ps aux, dpkg -l, sesión Wayland.

## Errores y aprendizaje
- hostname sin separador leyó siguientes comandos como opciones.
- last no instalado en Ubuntu, alternativa journalctl/who.
- Pipe partido hizo tail leer archivo inexistente.
- Quiz Linux inicial 47%, discriminadores: root, permisos, APFS, daemon/log, pwd/ps/chmod, apt update/upgrade, rootkit.

## Evidencias
Capturas en carpeta evidencias, sin datos sensibles.

## Método
Observar, aislar, probar, corregir, verificar, documentar.
