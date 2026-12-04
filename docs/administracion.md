# Administración del servidor de Náutica Bahía

## 1. Descripción del sistema

El servidor funciona con dos contenedores definidos en `docker-compose.yml`. El contenedor `web-lahmidi` usa Nginx y publica la web corporativa `nautica.local` y la tienda `tienda.local`. El contenedor `sftp-lahmidi` es el servidor SFTP por el que cada responsable sube el contenido de su sitio.

Los dos contenedores montan las mismas carpetas `sites/nautica` y `sites/tienda`, así que lo que se sube por SFTP es lo que sirve Nginx en ese mismo momento.

```
Navegador ── HTTP 8090 / HTTPS 8453 ──► web-lahmidi  ──► nautica.local  → sites/nautica
                                                     ──► tienda.local   → sites/tienda
                                                     ──► otro nombre    → conexión cerrada

Cliente SFTP ── 2222 ──► sftp-lahmidi ──► webnautica → sites/nautica
                                      ──► webtienda  → sites/tienda
```

| Servicio | Puerto del equipo | Puerto del contenedor |
| --- | --- | --- |
| HTTP | 8090 | 80 |
| HTTPS | 8453 | 443 |
| SFTP | 2222 | 22 |

Los puertos y el apellido de los contenedores se fijan con las variables `HTTP_PORT`, `HTTPS_PORT`, `SFTP_PORT` y `ALUMNO` antes de ejecutar `docker compose up -d`.

## 2. Configuración

| Archivo | Para qué sirve |
| --- | --- |
| `docker-compose.yml` | Define los contenedores, los puertos, las carpetas compartidas, los usuarios SFTP y la clave pública de despliegue |
| `nginx/conf.d/sitios.conf` | Sitios virtuales, sitio por defecto, HTTPS, redirección, zona privada y registros |
| `nginx/certs/` | Certificado del servidor y su clave privada |
| `nginx/auth/htpasswd` | Usuario de la zona privada con la contraseña cifrada |
| `sites/` | Contenido de la web y de la tienda |
| `ssh-keys/` | Par de claves de despliegue, del que solo la pública se instala en el servidor |

Cada cambio en `sitios.conf` se comprueba antes de aplicarlo. Si la comprobación da un error, se corrige la línea que indica y no se recarga.

```bash
docker exec web-lahmidi nginx -t
docker exec web-lahmidi nginx -s reload
```

Después se verifica con `curl` o con el navegador que el cambio funciona. Los cambios en `docker-compose.yml` se aplican con `docker compose up -d`, que vuelve a crear solo el contenedor que ha cambiado.

## 3. Sitios y certificado

| Sitio | Acceso | Carpeta |
| --- | --- | --- |
| nautica.local | Solo HTTPS, el HTTP redirige con un 301 | /var/www/nautica |
| tienda.local | HTTP | /var/www/tienda |
| Cualquier otro nombre | HTTP y HTTPS | Ninguna, se responde con 444 |

El certificado es autofirmado y está a nombre de `nautica.local`, con `nautica.local` y `tienda.local` como nombres válidos. Es válido del 4 de diciembre de 2026 al 4 de diciembre de 2027.

Para renovarlo se genera uno nuevo con `openssl` antes de que caduque, se sustituyen los dos archivos de `nginx/certs/` y se comprueba y recarga Nginx.

## 4. Medidas de seguridad

La web corporativa solo se sirve por HTTPS y cualquier visita por HTTP se redirige. La cabecera `Server` ya no muestra la versión de Nginx porque está activado `server_tokens off`.

El sitio por defecto cierra la conexión cuando el nombre pedido no es de la empresa, de modo que nadie ve una aplicación por error. La zona `/admin/` pide usuario y contraseña y solo existe dentro de HTTPS, así que las credenciales viajan cifradas.

Los usuarios SFTP no tienen contraseña y solo entran con la clave de despliegue, que a su vez está protegida con una passphrase. Cada usuario está enjaulado en su carpeta y no puede ver el sistema ni el otro sitio.

La clave privada SSH, la clave del certificado, el archivo de contraseñas y los registros están en el `.gitignore` y no se suben al repositorio.

## 5. Registros

Los registros de Nginx están en la carpeta `logs/` del proyecto, que en el contenedor es `/var/log/nginx`. Cada sitio tiene su propio registro de accesos y de errores, por ejemplo `nautica.access.log` y `nautica.error.log`. Los del servidor SFTP se consultan con `docker compose logs sftp`.

En los accesos se vigilan los 401 seguidos en `/admin/`, que pueden ser alguien probando contraseñas, y los 404 a rutas que no existen, típicos de un escaneo. En SFTP se vigilan los intentos con contraseña rechazados. En los registros de errores se buscan fallos del propio servidor.

La revisión del resumen de códigos y del registro SFTP se haría a diario, y el informe de GoAccess una vez por semana.

## 6. Problemas encontrados

El equipo del aula no permite guardar el archivo `hosts`, porque hace falta ser administrador. Para las pruebas con `curl` usé `--resolve`, y para el navegador abrí Chrome con un perfil aparte y la opción `--host-resolver-rules`, que lleva los dos nombres a mi equipo.

Al abrir Chrome desde Git Bash la terminal se quedó bloqueada y no ejecutaba nada más. Lo resolví abriendo otra terminal, repitiendo los `export`, y desde entonces lanzo Chrome con `&` al final.

Git Bash convierte las rutas que empiezan por `/` en rutas de Windows, lo que estropeaba el `-subj` del certificado y los comandos con rutas del contenedor. Lo evité con `export MSYS_NO_PATHCONV=1`. Por el mismo motivo, para montar la carpeta de registros en GoAccess usé `$(pwd -W)`, que da la ruta en formato Windows.

## 7. Qué haría falta para producción

Haría falta un dominio real con sus registros DNS apuntando a la IP pública del servidor, en lugar de usar `hosts` o `--resolve`. El certificado autofirmado se cambiaría por uno de una autoridad de certificación, por ejemplo Let's Encrypt, para que los navegadores no muestren avisos.

En el cortafuegos solo quedarían abiertos al público los puertos 80 y 443, y el acceso SFTP se limitaría a las direcciones de los responsables. Por último, habría que programar copias de seguridad de `sites/`, de la configuración y del certificado, guardadas fuera del servidor.
