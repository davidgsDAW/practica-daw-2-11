# Práctica 2.4 - Despliegue de WordPress en AWS EC2

## Estructura del repo
* `README.md`, `.gitignore` (sin `.env`, `*.tar.gz` ni `*.sql`)
* `conf/`: `000-default.conf` y `default-ssl.conf`
* `htaccess/`: `.htaccess` y `wp-admin.htaccess`
* `scripts/`: `.env.example`, `install_lamp.sh`, `setup_https.sh`, `deploy_wordpress_root_directory.sh`, `deploy_wordpress_own_directory.sh`, `backup_wordpress.sh`, `restore_wordpress.sh` y `replicate_to_remote.sh`

## Qué se ha hecho
* **AWS:** instancia Ubuntu 24.04 LTS, puertos 22/80/443 abiertos en el grupo de seguridad y Elastic IP asociada
* **Parte A:** `.env` configurado (fuera de Git), LAMP instalado (`install_lamp.sh`), HTTPS autofirmado con SAN (`setup_https.sh`), WordPress desplegado (`deploy_wordpress_root_directory.sh` o `deploy_wordpress_own_directory.sh`, mismo modo ambos), `.htaccess` aplicado y contenido creado (enlaces permanentes, plugin activo, entrada con imagen destacada y enlace interno)
* **Parte B:** copia generada con `backup_wordpress.sh` , enviada por `scp` con claves SSH y restaurada en el destino con `restore_wordpress.sh`, comprobando `grep -c`, cambiando clave de admin y borrando los paquetes en ambas máquinas

* ##Preguntas B4
* Receta vs. datos / copiar solo /var/www/html: Los scripts montan el entorno y el código; los datos (wordpress.sql y wp-content) son el contenido real. Copiar solo /var/www/html pierde la base de datos (entradas, usuarios, ajustes) y puede pisar configuraciones del destino.

* wp search-replace vs. sed: WordPress guarda cadenas serializadas en PHP con la longitud del texto; sed puede romper esa longitud al cambiar la IP, mientras wp search-replace la respeta.

* Raíz vs. directorio propio: Cambian rutas, WP_SITEURL/WP_HOME y index.php/.htaccess, así que ambos deben usar el mismo modo.*

* DROP DATABASE IF EXISTS: Borraría la base de datos y todo el contenido si vuelves a ejecutar el script.

* Datos sensibles: .env tiene credenciales y se excluye con .gitignore (en el repo solo va .env.example); el .tar.gz lleva usuarios y hashes, va con permisos 600 por SSH y se borra al acabar.

* Aviso del navegador y CA/Let's Encrypt: Cifra la conexión, pero el navegador no confía en un certificado autofirmado. Let's Encrypt o una CA del aula importada en los navegadores evitan el aviso.
