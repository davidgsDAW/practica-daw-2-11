# Práctica 2.4 - Despliegue de WordPress en AWS EC2

En esta práctica se automatiza el despliegue de WordPress sobre una pila LAMP con HTTPS autofirmado en una instancia EC2 de AWS (Parte A) y, posteriormente, se empaqueta y replica el sitio completo en la instancia de un compañero conservando su IP, su certificado y su base de datos (Parte B).

## Estructura del repositorio

* `README.md`: documentación del proceso, capturas de verificación y respuestas a las preguntas de B4.
* `.gitignore`: excluye del repositorio los archivos sensibles o temporales (`scripts/.env`, `*.tar.gz` y `*.sql`) para no subir credenciales ni copias de seguridad a GitHub.
* `conf/`:
  * `000-default.conf`: configuración del Virtual Host HTTP (puerto 80) con `AllowOverride All` para que funcionen los `.htaccess` y la redirección comentada hacia HTTPS.
  * `default-ssl.conf`: configuración del Virtual Host HTTPS (puerto 443) con `AllowOverride All` y las rutas al certificado y clave privada.
* `htaccess/`:
  * `.htaccess`: plantilla para la raíz del sitio que bloquea el acceso a `wp-config.php`, restringe `wp-login.php` a la IP de administración e incluye las reglas de reescritura de WordPress.
  * `wp-admin.htaccess`: plantilla que se copia en `wp-admin/.htaccess` para restringir el panel de administración por IP, manteniendo accesible `admin-ajax.php` para la parte pública.
* `scripts/`:
  * `.env.example`: plantilla con las variables de entorno de ejemplo que sí se sube al repositorio.
  * `install_lamp.sh`: instala Apache, PHP (con las extensiones necesarias para WordPress) y MySQL Server, copia `000-default.conf`, activa `mod_rewrite` y elimina el `index.html` por defecto.
  * `setup_https.sh`: genera el certificado autofirmado con OpenSSL (incluyendo `subjectAltName=IP:...`), configura `default-ssl.conf`, activa el módulo `ssl`, el sitio HTTPS y la redirección HTTP → HTTPS.
  * `deploy_wordpress_root_directory.sh`: descarga WordPress en `/var/www/html`, crea la base de datos y el usuario de forma idempotente (`IF NOT EXISTS`), configura `wp-config.php` con sus *security keys*, aplica los `.htaccess` y ajusta propietario (`www-data`) y permisos.
  * `deploy_wordpress_own_directory.sh`: igual que el anterior, pero instala WordPress dentro de `/var/www/html/wordpress` manteniendo la web visible desde la raíz (`WP_HOME` y `index.php` adaptado).
  * `backup_wordpress.sh`: genera un paquete `.tar.gz` en `/tmp` con el volcado `wordpress.sql`, `wp-content.tar.gz`, un `origen.env` (IP y modo de instalación) y un fichero `sha256`, con permisos `600`.
  * `restore_wordpress.sh`: verifica el `sha256` y que el modo de instalación coincida, hace copia previa de la BD del destino, importa `wordpress.sql`, sustituye `wp-content` con permisos correctos y reemplaza la IP del origen por la del destino con WP-CLI (`wp search-replace`).
  * `replicate_to_remote.sh`: *(ampliación opcional)* automatiza todo el despliegue y réplica en la instancia remota del compañero mediante SSH sin tener que entrar manualmente en ella.

---

## Qué se ha hecho

### Preparación en AWS
* Se ha creado una instancia EC2 con **Ubuntu Server 24.04 LTS**.
* En el **grupo de seguridad** se han abierto los puertos `22` (SSH), `80` (HTTP) y `443` (HTTPS).
* Se ha creado y asociado una **Elastic IP** para que la dirección pública no cambie al reiniciar la instancia y poder usarla en el certificado y en las URL de WordPress.

### Parte A. Despliegue automatizado en mi instancia
* **Configuración de `.env` (A1):** se han definido las credenciales de MySQL, la Elastic IP (`SERVER_NAME`), la organización del certificado y la IP autorizada de administración (`IP_ADMIN`). Este archivo permanece fuera de Git gracias a `.gitignore`.
* **Instalación de la pila LAMP (A2):** se ha ejecutado `sudo ./install_lamp.sh` desde la carpeta `scripts/` para dejar listos Apache, PHP, MySQL y `mod_rewrite`.
* **Configuración de HTTPS (A3):** con `sudo ./setup_https.sh` se ha generado el certificado autofirmado con extensión SAN (`subjectAltName=IP:...`) para que el navegador reconozca la IP, se ha habilitado SSL y se ha activado la redirección automática de HTTP (301) a HTTPS.
* **Despliegue de WordPress (A4 / A5):** se ha ejecutado `deploy_wordpress_root_directory.sh` (o `deploy_wordpress_own_directory.sh`, utilizando el mismo modo en origen y destino). Al sustituir las *security keys* en `wp-config.php` con `sed`, se usa `tr '\n' ' '` para **convertir los saltos de línea en espacios** y meter todas las claves en una sola línea, ya que `sed` falla si el texto de reemplazo contiene saltos de línea sin escapar.
* **Seguridad mínima con `.htaccess` (A6):** se han aplicado las reglas para denegar el acceso directo a `wp-config.php` (evitando exponerlo si PHP falla) y limitar `wp-login.php` y `wp-admin/` únicamente a `IP_ADMIN` (devolviendo `403 Forbidden` desde otras IPs).
* **Contenido inicial (A7):** se ha completado el asistente web en `https://TU_IP`, se han activado los enlaces permanentes (*Nombre de la entrada*), se ha activado un plugin y se ha creado una entrada con imagen destacada y un enlace interno.

### Parte B. Réplica en la instancia del compañero
* **Copia de seguridad (B1):** con `sudo ./backup_wordpress.sh` se ha generado el paquete `.tar.gz` junto con su suma de verificación `sha256`.
* **Transferencia segura (B3):** se han configurado claves SSH (`ed25519`) añadiendo la clave pública en el `authorized_keys` del destino, y se ha enviado el paquete mediante `scp`.
* **Restauración (B2 / B3):** en la instancia destino (ya desplegada con la Parte A y en el mismo modo), se ha ejecutado `sudo ./restore_wordpress.sh paquete.tar.gz`.
* **Comprobación y limpieza:** se ha verificado que el contenido se ve en `https://IP_COMPAÑERO`, que `curl -sk https://IP_COMPAÑERO/ | grep -c TU_IP` devuelve `0`, que se mantienen el HTTPS y los `403`, se ha cambiado la contraseña del administrador con `wp user update` y se han borrado los paquetes `.tar.gz` en ambas máquinas.

---

## Capturas de verificación

| Paso | Qué demuestra la captura |
| :--- | :--- |
| **Preparación** | Instancia EC2, grupo de seguridad (22/80/443) y Elastic IP asociada. |
| **A3** | Salida de `openssl s_client` con el SAN de la IP, certificado en el navegador y `curl -I http://TU_IP` con redirección `301`. |
| **A4 / A5** | `ls -l` de `/var/www/html` y `wp-config.php`, y salida de una segunda ejecución del script sin errores. |
| **A6** | `curl -I` sobre `wp-config.php` devolviendo `403` y captura del `403` en `wp-login.php` desde otra IP. |
| **A7** | Entrada de WordPress con enlace permanente, imagen destacada y enlace interno. |
| **B1 / B2** | Salida de `backup_wordpress.sh` y de `restore_wordpress.sh` en la instancia destino. |
| **B3** | Captura de `https://IP_COMPAÑERO` con el contenido replicado y salida de `grep -c` devolviendo `0`. |

---

## Preguntas B4

1. **¿Qué diferencia hay entre replicar la receta (los scripts) y replicar los datos? ¿Qué se perdería si solo copiaras `/var/www/html`?**  
   Los scripts montan el entorno y el código base de WordPress; los datos (`wordpress.sql` y `wp-content`) contienen el sitio real. Si solo se copiara `/var/www/html`, se perdería la base de datos (entradas, páginas, usuarios, ajustes y enlaces) y se podrían pisar configuraciones propias del destino como `wp-config.php`.

2. **¿Por qué se usa `wp search-replace` y no un `sed` sobre `wordpress.sql`?**  
   Porque WordPress almacena muchos ajustes en PHP serializado, donde cada cadena va acompañada de su longitud exacta. Un `sed` cambia la IP pero no actualiza esas longitudes, corrompiendo los datos; `wp search-replace` sí deserializa, reemplaza y vuelve a serializar correctamente.

3. **¿Por qué no se puede replicar directamente de una instalación en la raíz a una en su propio directorio?**  
   Porque cambian las rutas del servidor, las constantes `WP_SITEURL` y `WP_HOME`, la ubicación de `wp-config.php` y la configuración de `index.php` y `.htaccess`. Por eso `restore_wordpress.sh` comprueba que ambos usen el mismo modo antes de restaurar.

4. **¿Qué pasaría si `deploy_wordpress_root_directory.sh` usara `DROP DATABASE IF EXISTS` y lo ejecutaras en una instancia con contenido?**  
   Borraría por completo la base de datos existente junto con todas las entradas, usuarios y ajustes. Usar `CREATE DATABASE IF NOT EXISTS` permite que el script sea idempotente y se pueda reejecutar sin pérdida de datos.

5. **¿Qué información sensible hay en el repositorio, en `.env` y en el paquete, y cómo la has protegido?**  
   * El archivo `.env` contiene contraseñas y datos de acceso: se excluye con `.gitignore` y en el repositorio solo se sube `.env.example`.
   * El paquete `.tar.gz` contiene usuarios, correos y hashes de contraseñas: se genera con permisos `600`, se transfiere cifrado por `scp`/SSH y se elimina de ambas instancias al terminar la réplica.

6. **¿Por qué avisa el navegador con tu certificado si la conexión va cifrada? ¿Qué cambiaría con Let's Encrypt o una CA del aula?**  
   El navegador cifra el tráfico correctamente, pero muestra el aviso porque no confía en quien ha firmado el certificado (la propia instancia). Con un certificado de **Let's Encrypt** o firmado por una **CA del aula** previamente importada en los navegadores, la cadena de confianza sería válida y el aviso desaparecería.