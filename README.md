# Práctica: HTTPS con Let’s Encrypt (modo local), Docker y Docker Compose
Despliegue de Aplicaciones Web — Curso 2025/2026

## 1. Introducción
En esta práctica vamos a desplegar un sitio web PrestaShop ejecutándose mediante Docker y Docker Compose, habilitando HTTPS en un entorno local utilizando la imagen HTTPS-PORTAL. Debido a que trabajamos en localhost, no usaremos AWS, EC2, IPs públicas ni dominios reales. En su lugar, configuraremos un dominio local falso usando el archivo hosts del sistema.

## 2. Objetivo de la práctica
El objetivo es simular un entorno de producción pero en local, obteniendo un certificado autofirmado mediante HTTPS-PORTAL, permitiendo acceder al sitio web en https://midominio.local.

## 3. Requisitos previos
Antes de comenzar, se debe tener instalado:
Docker


Docker Compose


Un editor de texto


Permisos de administrador para editar el archivo hosts



## 4. Pasos realizados
A continuación se describen los pasos seguidos para completar la práctica.
4.1 Crear la carpeta del proyecto
Se crea un directorio llamado prestashop-https y se accede a él.
4.2 Crear el archivo docker-compose.yml
Dentro de la carpeta, se crea un archivo llamado docker-compose.yml con la siguiente configuración:
docker-compose.yml

(El contenido completo se añadirá en la sección 5)
Este archivo define los servicios:
mysql: Base de datos para PrestaShop


phpmyadmin: Herramienta web de administración de MySQL


prestashop: Aplicación web principal


https-portal: Servicio encargado de habilitar HTTPS


4.3 Configurar el archivo hosts
Como no usamos AWS ni un dominio real, se crea un dominio local falso.
Se añade esta línea al archivo hosts del sistema:
127.0.0.1   midominio.local

Esto permite acceder al proyecto desde https://midominio.local.
4.4 Iniciar los contenedores
En la carpeta del proyecto se ejecuta:
docker compose up -d

Esto descarga las imágenes, crea los contenedores y levanta todos los servicios.
4.5 Comprobar el funcionamiento
Acceso a PrestaShop (HTTPS):
 https://midominio.local

 El navegador mostrará un aviso por certificado autofirmado. Es normal y puede aceptarse.


Acceso a phpMyAdmin:
 http://localhost:8080


Usuario: ps_user
 Contraseña: ps_password
4.6 Detener los contenedores (opcional)
Si se desea detener todo:
docker compose down


## 5. Archivo docker-compose.yml utilizado
version: '3.4'

services:
  mysql:
    image: mysql:9.1
    environment:
      - MYSQL_ROOT_PASSWORD=root
      - MYSQL_DATABASE=prestashop
      - MYSQL_USER=ps_user
      - MYSQL_PASSWORD=ps_password
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - backend-network
    restart: always

  phpmyadmin:
    image: phpmyadmin:5.2.1
    ports:
      - 8080:80
    environment:
      - PMA_ARBITRARY=1
    networks:
      - backend-network
      - frontend-network
    depends_on:
      - mysql
    restart: always

  prestashop:
    image: prestashop/prestashop:8
    environment:
      - DB_SERVER=mysql
    volumes:
      - prestashop_data:/var/www/html
    networks:
      - backend-network
      - frontend-network
    restart: always
    depends_on:
      - mysql

  https-portal:
    image: steveltn/https-portal:1
    ports:
      - 80:80
      - 443:443
    environment:
      DOMAINS: "midominio.local -> http://prestashop:80"
      STAGE: "local"
    networks:
      - frontend-network
    restart: always

volumes:
  mysql_data:
  prestashop_data:

networks:
  backend-network:
  frontend-network:


## 6. Acceso al sitio web
URL del sitio web con HTTPS habilitado:
 https://midominio.local



## 7. URL del repositorio de GitHub
(El alumno insertará aquí la URL del repositorio donde suba esta práctica.)
Ejemplo:
https://github.com/usuario/prestashop-https


## 8. Conclusiones
Se ha logrado desplegar PrestaShop en entorno local con soporte HTTPS utilizando un dominio simulado y un certificado autofirmado generado automáticamente. La solución replica el comportamiento de un servidor real, pero sin necesidad de emplear AWS ni dominios públicos.
