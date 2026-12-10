# Hardening inicial de una máquina virtual

Configuración básica de seguridad de una máquina virtual con **Ubuntu 26.04 LTS** en Oracle VirtualBox.

## 1. Creación de la máquina virtual

Creé una máquina virtual llamada `ciberseguridad`, con 4 GB de memoria, 2 procesadores y un disco de 30 GB.

**Por qué importa:** la máquina virtual es un entorno aislado donde se puede practicar sin afectar el sistema principal.

## 2. Red en modo NAT

Verifiqué que el adaptador de red estuviera en modo **NAT**.

![Configuración de red NAT](capturas/1-red-nat.png)

**Por qué importa:** con NAT la máquina virtual puede salir a internet, pero otros equipos de la red no pueden conectarse directamente a ella.

## 3. Instalación del sistema operativo

Instalé Ubuntu 26.04 LTS, una versión con soporte de largo plazo.

![Sistema instalado](capturas/2-instalacion.png)

**Por qué importa:** una versión con soporte sigue recibiendo parches de seguridad.

## 4. Usuario sin privilegios

Creé el usuario `estudiante` y comprobé que no pertenece al grupo `sudo`.

![Usuarios del sistema](capturas/3-usuarios.png)

**Por qué importa:** es el principio de mínimo privilegio. Si alguien compromete una cuenta común, no puede usarla directamente para administrar el sistema.

## 5. Actualización del sistema

Ejecuté `sudo apt update` y `sudo apt upgrade`. Al finalizar no quedaban paquetes para instalar en ese momento (`Upgrading: 0`). Ubuntu dejó 16 paquetes pendientes porque los distribuye de forma gradual (*phasing*).

![Sistema actualizado](capturas/4-actualizacion.png)

**Por qué importa:** las actualizaciones corrigen vulnerabilidades conocidas que un atacante podría aprovechar.

## 6. Instantánea "Hardening Inicial"

Apagué la máquina virtual y tomé una instantánea.

![Lista de instantáneas](capturas/5-snapshot.png)

**Por qué importa:** permite volver a este estado limpio si algo se rompe o la máquina se infecta durante una práctica.
