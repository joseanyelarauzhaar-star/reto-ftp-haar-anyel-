# Memoria del reto FTP

## Despliegue

**R1. Repositorio público.** El usuario `anonymous` entra sin contraseña en `/srv/ftp/publico`, que pertenece a root. Puede descargar, pero subir y borrar están desactivados (`anon_upload_enable=NO`, `anon_mkdir_write_enable=NO`, `anon_other_write_enable=NO`).

![Figura 1](figuras/figura1_anonimo.png)

*Figura 1. anonymous descarga `catalogo.txt` (226), la subida se rechaza (550) y tras `cd ..` sigue en `/`.*

**R2. Colaborador enjaulado.** `fotografo` tiene shell `/usr/sbin/nologin`, así que no puede abrir consola. Con `chroot_local_user=YES` su home es su raíz. La home pertenece a root (vsftpd no admite una raíz de jaula escribible) y dentro tiene `reportajes/`, donde sí puede escribir.

![Figura 2](figuras/figura2_fotografo.png)

*Figura 2. fotografo conecta con lftp: `PWD` devuelve `257 "/"` y sube `reportaje1.txt` a `reportajes`.*

**R3. FTPS explícito.** Certificado autofirmado RSA de 2048 bits creado con OpenSSL. Con `force_local_logins_ssl=YES` y `force_local_data_ssl=YES`, los usuarios locales solo pueden entrar cifrando.

![Figura 3](figuras/figura3_rechazo_plano.png)

*Figura 3. El cliente `ftp` sin TLS se rechaza con `530 Non-anonymous sessions must use encryption.` antes de pedir la contraseña.*

![Figura 4](figuras/figura4_tls.png)

*Figura 4. FileZilla negocia TLS (Inicializando TLS → Conexión TLS establecida) y fotografo entra en su jaula.*

![Figura 5](figuras/figura5_git_log.png)

*Figura 5. Historial de commits del repositorio (`git log --oneline`).*

## Bitácora de incidencias

**Incidencia 1. vsftpd no arranca tras editar la configuración**

- **Síntoma:** `systemctl status vsftpd` mostraba `failed` con `status=2/INVALIDARGUMENT`, sin decir qué línea fallaba.
- **Causa:** errores de escritura en `vsftpd.conf`: `anoun_` en lugar de `anon_`, guiones en lugar de guiones bajos (`max-clients`) y un valor no válido en `anon_other_write_enable`. vsftpd se niega a arrancar si no reconoce una directiva o su valor.
- **Solución:** ejecutar `sudo vsftpd /etc/vsftpd.conf` a mano, que muestra el error exacto (`500 OOPS: bad bool value in config file for: anon_other_write_enable`). Corregí las líneas con `sed` y reinicié el servicio.

**Incidencia 2. "could not bind listening IPv4 socket"**

- **Síntoma:** al validar la configuración otra vez, apareció `500 OOPS: could not bind listening IPv4 socket` y el servicio seguía sin arrancar.
- **Causa:** en la prueba anterior cerré vsftpd con Ctrl+Z en vez de Ctrl+C. Ctrl+Z solo pausa el proceso, que siguió ocupando el puerto 21.
- **Solución:** `sudo pkill -9 vsftpd` para cerrar el proceso pausado, comprobar con `sudo ss -tlnp | grep :21` que el puerto quedaba libre, y `sudo systemctl restart vsftpd`.
