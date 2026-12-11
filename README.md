# Reto FTP · Servidor FTP corporativo (Estudio Creativo Galaxia)

Servicios en Red (MP0227) · UD4 · Práctica 3 · IES de Teis · Curso 2026/2027
Alumno/a: José Anyel Arauz Haar

## Sistema elegido

**Linux: Ubuntu Server con vsftpd.** Reutilicé las máquinas de la práctica 1:

| Máquina | Papel | IP |
| --- | --- | --- |
| ficheros | Servidor vsftpd | 192.168.10.20 |
| cliente-ftp | Cliente Linux (ftp, lftp) | 192.168.10.100 |
| srv-win | Cliente Windows (FileZilla) | 192.168.10.1 |

Las tres están en la red interna de VirtualBox. El nombre `ficheros.empresa.test` se resuelve con el fichero hosts.

## Requisitos cumplidos

| Requisito | Cómo se cumple | Evidencia |
| --- | --- | --- |
| R1. Repositorio público anónimo | `anonymous_enable=YES`, raíz `/srv/ftp/publico` (de root, 755) y escritura anónima en NO | Figura 1 |
| R2. Colaborador `fotografo` enjaulado | Shell `/usr/sbin/nologin`, `chroot_local_user=YES`, home de root y subcarpeta `reportajes` suya | Figura 2 |
| R3. FTPS explícito obligatorio | Certificado autofirmado con OpenSSL, `ssl_enable=YES`, `force_local_logins_ssl=YES` y `force_local_data_ssl=YES` | Figuras 3 y 4 |

## Cómo desplegarlo

1. Instalar el servicio: `sudo apt install vsftpd`
2. Crear el repositorio público:
   ```bash
   sudo mkdir -p /srv/ftp/publico
   echo "Catalogo de productos y servicios" | sudo tee /srv/ftp/publico/catalogo.txt
   sudo chown -R root:root /srv/ftp && sudo chmod 755 /srv/ftp /srv/ftp/publico
   ```
3. Crear el colaborador:
   ```bash
   sudo adduser --shell /usr/sbin/nologin fotografo
   sudo chown root:root /home/fotografo && sudo chmod 755 /home/fotografo
   sudo mkdir /home/fotografo/reportajes
   sudo chown fotografo:fotografo /home/fotografo/reportajes
   ```
   `/usr/sbin/nologin` debe figurar en `/etc/shells`.
4. Crear el certificado:
   ```bash
   sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
     -keyout /etc/ssl/private/vsftpd.key -out /etc/ssl/certs/vsftpd.crt
   sudo chmod 600 /etc/ssl/private/vsftpd.key
   ```
5. Copiar `configs/vsftpd.conf` en `/etc/vsftpd.conf` y reiniciar: `sudo systemctl restart vsftpd`

## Repositorio remoto

Plataforma elegida: **GitHub**. Es la más utilizada, es gratuita y no necesita instalar nada en el servidor.

URL del repositorio: https://github.com/joseanyelarauzhaar-star/reto-ftp-haar-anyel-

## Contenido

- `memoria.md`: explicación del despliegue y bitácora de incidencias
- `figuras/`: evidencias gráficas (figuras 1 a 5)
- `configs/vsftpd.conf`: configuración del servicio
