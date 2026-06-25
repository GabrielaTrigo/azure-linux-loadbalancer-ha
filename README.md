# Sistema Distribuido de Alta Disponibilidad y Balanceo de Carga 

Este proyecto implementa una arquitectura distribuida local mediante **virtualización a nivel de Sistema Operativo (Contenedores)** utilizando **Docker** y **WSL 2** como motor de ejecución sobre el Kernel de Linux. El objetivo es emular un entorno de producción de alta disponibilidad con tolerancia a fallos utilizando un balanceador de carga Nginx configurado bajo el algoritmo **Round-Robin**.

---
## 🏗️ Arquitectura del Sistema

La topología de red virtual implementada consta de tres microservicios aislados dentro de una red privada virtual de Docker (`red-telematica`):

1. **`Balanceador-Simulado` (Proxy Inverso):** Servidor Nginx que actúa como punto de entrada único en el puerto público `80`. Distribuye el tráfico entrante de forma alternada.
2. **`Nodo-Linux-01` (Servidor Web 1):** Servidor Nginx que procesa las peticiones enviadas por el balanceador y sirve el contenido del nodo 1.
3. **`Nodo-Linux-02` (Servidor Web 2):** Servidor Nginx idéntico al nodo 1, encargado de recibir la otra mitad de la carga de cómputo.

```markdown

                  [ Peticiones Clientes ]
                    ( http://localhost )
                             │
                             ▼
                ┌─────────────────────────┐
                │   Balanceador-Simulado  │ (Nginx - Puerto 80)
                └────────────┬────────────┘
                             │
               ┌─────────────┴─────────────┐  (Algoritmo Round-Robin)
               ▼                           ▼
       ┌───────────────┐           ┌───────────────┐
       │ Nodo-Linux-01 │           │ Nodo-Linux-02 │
       │  (Nodo Web 1) │           │  (Nodo Web 2) │
       └───────────────┘           └───────────────┘
```

---
## 🛠️ Componentes y Configuración

### 1. Orquestación: `docker-compose.yml`
Define la infraestructura como código, aislando los recursos de memoria, almacenamiento interconectado (volúmenes) y asignación de puertos del sistema operativo anfitrión.

### 2. Mecanismo de Distribución: `nginx.conf`
Configura la directiva `upstream` para definir el clúster de servidores y utiliza el método Round-Robin de Nginx para conmutar las conexiones de socket TCP de forma cíclica.

---

## 🚀 Guía de Despliegue Rápido

Esta guía está diseñada para inicializar el laboratorio asumiendo que ya se cuenta con **Docker Desktop** en ejecución interconectado con el backend de **WSL 2** en el sistema operativo anfitrión.

### Paso 1: Clonar el Repositorio
Abra su terminal de preferencia (Git Bash, PowerShell o CMD) y descargue el código fuente del proyecto:
```bash
git clone https://github.com/GabrielaTrigo/azure-linux-loadbalancer-ha
```
Ingrese al directorio raíz que se acaba de generar tras la clonación:
```
cd azure-linux-loadbalancer-ha
```
### Paso 2: Inicializar la Arquitectura Distribuida
Ejecute el comando de orquestación en la terminal de Windows para descargar las imágenes de Linux/Nginx y encender los tres servicios en segundo plano (detached mode):
```
docker compose up -d
```
El motor de Docker interpreta el archivo docker-compose.yml, crea una red privada virtual aislada llamada red-telematica, monta los volúmenes locales indexados a las carpetas (nodo1 y nodo2) y enciende en paralelo los procesos correspondientes en el kernel.

### Paso 3: Verificación Inicial del Balanceo

Abra su navegador web y navegue a: 
```
http://localhost
```
Se desplegará el mensaje: "Hola desde el Nodo Linux 01".
 
Presione la tecla F5 (o actualice la página) consecutivamente.

---
## 🛡️ Pruebas de Resiliencia y Tolerancia a Fallos (DoS)

### 1. Ingresar al entorno Linux e instalar ApacheBench

En la terminal integrada de VS Code (u otra consola), ejecutamos el comando para mutar el entorno hacia el subsistema nativo de Linux:
```
wsl
```
Una vez dentro de la terminal de Ubuntu, actualizamos los repositorios e instalamos las herramientas de utilidad de Apache:

```
sudo apt update && sudo apt install apache2-utils -y
```
### 2. Lanzar un Ataque de Denegación de Servicio (DoS) Simulado
Ejecutamos un test de estrés enviando 10,000 peticiones masivas distribuidas en ráfagas de 100 conexiones concurrentes directo al proxy inverso:

```
ab -n 10000 -c 100 http://localhost/
```

### 3. Simular la Caída del Nodo en Caliente
Mientras el tráfico golpea la arquitectura, se procede a detener el contenedor del Nodo-Linux-01.

Al actualizar el navegador web `http://localhost` tras detener el primer servidor, el balanceador Nginx detecta la interrupción del socket TCP en milisegundos. De forma 100% transparente para el usuario, redirige el tráfico legítimo hacia el Nodo-Linux-02. La plataforma nunca experimenta downtime.