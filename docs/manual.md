# Manual: ProFTPD + MariaDB en AWS

Servidor FTP seguro con usuarios virtuales en base de datos, acceso anónimo, modo pasivo, usuarios enjaulados y FTPS obligatorio.

**Datos del escenario**

| Elemento | Valor |
|---|---|
| `ftp-srv` | IP privada `172.31.22.147`, IP elástica `107.20.68.190` |
| `db-srv` | IP privada `172.31.29.68` |
| Sistema | Ubuntu Server 24.04 LTS (`t3.micro`) |

## 1. Security Groups

Se crean dos grupos en la misma VPC.

- `sg-ftp`: 21/tcp y 49152-65534/tcp desde cualquier origen; 22/tcp solo desde mi IP.
- `sg-db`: 3306/tcp **solo desde `sg-ftp`**; 22/tcp solo desde mi IP.

![Security Groups](img/Captura%20de%20pantalla%202026-12-01%20115631.png)

Para conectar con EC2 Instance Connect desde el navegador hay que permitir SSH desde el rango del servicio (`18.206.107.24/29` en `us-east-1`).

## 2. Instancias e IP elástica

Se lanzan dos instancias Ubuntu 24.04, `ftp-srv` (con `sg-ftp`) y `db-srv` (con `sg-db`), en la misma subred. A `ftp-srv` se le asocia una IP elástica, necesaria para el modo pasivo.

![Instancias](img/Captura%20de%20pantalla%202026-12-01%20115706.png)
![IP elástica](img/Captura%20de%20pantalla%202026-12-01%20115740.png)

## 3. MariaDB en `db-srv`

```bash
sudo apt update
sudo apt install -y mariadb-server
sudo mysql_secure_installation
```

![mysql_secure_installation](img/Captura%20de%20pantalla%202026-12-01%20115816.png)

Se hace que escuche en la IP privada, editando `/etc/mysql/mariadb.conf.d/50-server.cnf`:

```
bind-address = 172.31.29.68
```

```bash
sudo systemctl restart mariadb
ss -tlnp | grep 3306
```

## 4. Base de datos, tabla y usuario

Se ejecuta `db/init.sql`: crea `ftpdb`, la tabla `ftpusers` y el usuario `proftpd`, que solo puede conectar desde `172.31.22.147` y solo tiene `SELECT` y `UPDATE` sobre esa tabla.

![Base de datos y tabla](img/Captura%20de%20pantalla%202026-12-01%20115902.png)
![Usuario de BD](img/Captura%20de%20pantalla%202026-12-01%20115913.png)

### Prueba de conexión desde `ftp-srv`

```bash
sudo apt install -y mariadb-client
mysql -h 172.31.29.68 -u proftpd -p ftpdb -e 'SHOW TABLES;'
```

![Conexión a la BD](img/Captura%20de%20pantalla%202026-12-01%20115952.png)

## 5. ProFTPD en `ftp-srv`

```bash
sudo apt install -y proftpd-basic proftpd-mod-mysql proftpd-mod-crypto
sudo groupadd -g 2001 ftpgroup
sudo useradd -u 2001 -g 2001 -d /srv/ftp -s /usr/sbin/nologin -M ftpuser
sudo mkdir -p /srv/ftp/publico
sudo chown -R ftpuser:ftpgroup /srv/ftp
```

Todos los usuarios virtuales se asignan al UID/GID 2001 (`ftpuser:ftpgroup`).

## 6. Configuración

Los ficheros están en la carpeta `ftp/` del repositorio.

| Requisito | Directivas en `proftpd.conf` |
|---|---|
| Usuarios en base de datos | `Include sql.conf` y `AuthOrder mod_sql.c mod_auth_unix.c` |
| Usuarios enjaulados | `DefaultRoot ~` |
| Carpeta automática | `CreateHome on 755 dirmode 755` |
| Acceso anónimo (solo lectura) | `<Anonymous /srv/ftp/publico>` con `<Limit WRITE> DenyAll` |
| Modo pasivo | `PassivePorts 49152 65534` y `MasqueradeAddress 107.20.68.190` |
| Mensaje de bienvenida | `ServerIdent` y `DisplayConnect /etc/proftpd/welcome.msg` |
| Modo seguro forzoso | `TLSEngine on` y `TLSRequired on` |

En `sql.conf`, `SQLConnectInfo` apunta a `db-srv` por su IP privada. El fichero pertenece a root con permisos 600 porque contiene la contraseña.

### Certificado autofirmado

```bash
sudo openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout /etc/proftpd/ftp.key -out /etc/proftpd/ftp.crt -subj "/CN=ftp-srv"
sudo chmod 600 /etc/proftpd/ftp.key
```

### Arranque y comprobación TLS

```bash
sudo proftpd -t
sudo systemctl restart proftpd
openssl s_client -connect 127.0.0.1:21 -starttls ftp </dev/null
```

![Comprobación TLS](img/Captura%20de%20pantalla%202026-12-01%20120121.png)

## 7. Alta de usuarios

El hash se genera en `ftp-srv`:

```bash
openssl passwd -6 'Clave_Usuario1'
```

Y se inserta en `db-srv`:

```sql
USE ftpdb;
INSERT INTO ftpusers (userid, passwd, homedir)
VALUES ('usuario1', '<hash>', '/srv/ftp/usuario1');
```

## 8. Pruebas

Cliente FileZilla, host `107.20.68.190`, puerto 21, cifrado *Requerir FTP explícito sobre TLS*.

**Acceso anónimo.** Entra en `/publico` y no puede subir ficheros.
![Anónimo](img/Captura%20de%20pantalla%202026-12-01%20120335.png)

**Usuario virtual.** Entra, lista y transfiere (prueba del modo pasivo).
![Usuario](img/Captura%20de%20pantalla%202026-12-01%20120540.png)
**Jaula.** No puede salir de su carpeta.
![Jaula](img/11-jaula.png)
![Jaula](img/Captura%20de%20pantalla%202026-12-01%20120647.png)
**Clave incorrecta.** Responde `530 Login incorrect`.
![Clave incorrecta](img/12-clave-incorrecta.png)

**Contador de accesos.** Desde `db-srv`:

```sql
SELECT userid, login_count, last_login FROM ftpusers;
```

![Contador](img/13-contador.png)

## 9. Problemas encontrados y soluciones

| Problema | Causa | Solución |
|---|---|---|
| EC2 Instance Connect: «Port 22 (SSH) is not authorized» | El Security Group solo permitía SSH desde mi IP | Añadir SSH desde `18.206.107.24/29` |
| `apt update` daba `connection timed out` | Sin salida a Internet (reglas de salida o ruta) | Revisar reglas de salida del SG y la ruta al Internet Gateway |
| `mysql -h ...` daba `ERROR 2002 (115)` | El Security Group de la BD bloqueaba el 3306 | Regla 3306 con origen `sg-ftp` o la IP privada de `ftp-srv` |
| `welcome.msg` no se mostraba tras el login | `DisplayLogin` busca el fichero en la jaula del usuario | Usar `DisplayConnect` con ruta absoluta |

## 10. Mejoras de seguridad

- Reducir el rango pasivo (por ejemplo `50000-50010`) para exponer menos puertos.
- Usar un certificado firmado por una CA en lugar de uno autofirmado.
- Cifrar el enlace entre ProFTPD y MariaDB con TLS.
