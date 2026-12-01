# Servidor FTP seguro con ProFTPD + MariaDB en AWS

Práctica ASIR. Servidor FTP en AWS con usuarios virtuales almacenados en una base de datos, acceso anónimo de solo lectura, modo pasivo y FTPS obligatorio.

## Arquitectura

| Servidor | Función | Software |
|---|---|---|
| `ftp-srv` | Servidor FTP | Ubuntu 24.04, ProFTPD, `mod_sql`, `mod_tls` |
| `db-srv` | Base de datos | Ubuntu 24.04, MariaDB (`ftpdb`) |

- Ambas instancias EC2 están en la misma VPC y se comunican por **IP privada**.
- `ftp-srv` tiene una **IP elástica** para el acceso desde Internet.

```
Cliente FTP ──21 + pasivos (FTPS)──> ftp-srv ──3306──> db-srv
                                    (ProFTPD)         (MariaDB)
```

## Características

- Virtualización en **AWS** (2 instancias EC2).
- **Conexiones anónimas**: solo lectura, enjauladas en `/srv/ftp/publico`.
- **Modo pasivo**: puertos `49152-65534` (`PassivePorts`), con `MasqueradeAddress` apuntando a la IP elástica.
- **Firewall** con Security Groups (ver tabla).
- **Mensaje de bienvenida** personalizado (`ServerIdent` y `DisplayConnect`).
- **Usuarios virtuales** en la tabla `ftpusers` de MariaDB (hash en formato crypt).
- **Usuarios enjaulados** en su carpeta (`DefaultRoot ~`), creada en el primer acceso (`CreateHome`).
- **Modo seguro forzoso**: FTPS con TLS 1.2/1.3 (`TLSRequired on`).

## Reglas de firewall (Security Groups)

| Grupo | Puerto | Origen | Uso |
|---|---|---|---|
| `sg-ftp` | 21/tcp | 0.0.0.0/0 | Control FTP |
| `sg-ftp` | 49152-65534/tcp | 0.0.0.0/0 | Datos en modo pasivo |
| `sg-ftp` | 22/tcp | Mi IP | Administración SSH |
| `sg-db` | 3306/tcp | `sg-ftp` | MariaDB, solo desde el servidor FTP |
| `sg-db` | 22/tcp | Mi IP | Administración SSH |

## Contenido del repositorio

| Ruta | Descripción |
|---|---|
| `docs/manual.md` | Manual paso a paso con capturas |
| `docs/img/` | Capturas del manual |
| `db/init.sql` | Base de datos, tabla y usuario de BD |
| `ftp/proftpd.conf` | Configuración principal: anónimo, jaula, pasivo, TLS y bienvenida |
| `ftp/sql.conf` | Autenticación contra MariaDB (`mod_sql`) |
| `ftp/welcome.msg` | Mensaje de bienvenida |

> **Nota:** el certificado y la clave privada **no se incluyen** por seguridad. Hay que generarlos (paso 5). La contraseña de la BD aparece como `CLAVE_BD`: sustitúyela por la tuya.

## Puesta en marcha

### 1. Infraestructura en AWS
Crear los Security Groups, las dos instancias Ubuntu 24.04 en la misma VPC y asociar una IP elástica a `ftp-srv` (ver el manual).

### 2. Base de datos (`db-srv`)
```bash
sudo apt update && sudo apt install -y mariadb-server
# En /etc/mysql/mariadb.conf.d/50-server.cnf:  bind-address = <IP privada de db-srv>
sudo systemctl restart mariadb
sudo mysql < db/init.sql
```
Antes de ejecutar `init.sql`, cambia `CLAVE_BD` y la IP del usuario `proftpd` por la IP privada de `ftp-srv`.

### 3. Servidor FTP (`ftp-srv`)
```bash
sudo apt update
sudo apt install -y proftpd-basic proftpd-mod-mysql proftpd-mod-crypto mariadb-client
sudo groupadd -g 2001 ftpgroup
sudo useradd -u 2001 -g 2001 -d /srv/ftp -s /usr/sbin/nologin -M ftpuser
sudo mkdir -p /srv/ftp/publico
sudo chown -R ftpuser:ftpgroup /srv/ftp
```

### 4. Configuración
```bash
sudo cp ftp/proftpd.conf ftp/welcome.msg /etc/proftpd/
sudo cp ftp/sql.conf /etc/proftpd/
sudo chown root:root /etc/proftpd/sql.conf && sudo chmod 600 /etc/proftpd/sql.conf
```
Edita `/etc/proftpd/sql.conf` y sustituye `CLAVE_BD` por la contraseña real. Comprueba también que `MasqueradeAddress` en `proftpd.conf` tiene tu IP elástica.

### 5. Certificado autofirmado
```bash
sudo openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout /etc/proftpd/ftp.key -out /etc/proftpd/ftp.crt -subj "/CN=ftp-srv"
sudo chmod 600 /etc/proftpd/ftp.key
```

### 6. Arranque
```bash
sudo proftpd -t
sudo systemctl restart proftpd
sudo systemctl status proftpd
```

### 7. Alta de usuarios
En `ftp-srv`, generar el hash:
```bash
openssl passwd -6 'Clave_Usuario1'
```
En `db-srv`, insertar el usuario:
```sql
USE ftpdb;
INSERT INTO ftpusers (userid, passwd, homedir)
VALUES ('usuario1', '<hash>', '/srv/ftp/usuario1');
```

## Pruebas

Conectar con **FileZilla** o **WinSCP**:

- **Host:** IP elástica de `ftp-srv`, **puerto** 21.
- **Cifrado:** *Requerir FTP explícito sobre TLS*. Aceptar el certificado autofirmado.

| Prueba | Resultado esperado |
|---|---|
| Usuario `anonymous` | Accede a `/publico` y no puede subir ficheros |
| Usuario de la BD con clave correcta | Accede, lista y transfiere (modo pasivo) |
| Clave incorrecta | `530 Login incorrect` |
| Salir de la carpeta (`cd ..`) | No es posible (jaula) |
| Conexión sin cifrado | Rechazada (FTPS obligatorio) |
| `enabled = 0` en la BD | El usuario deja de poder entrar |

## Seguridad

- No se publican contraseñas, claves privadas ni el `.pem` de AWS.
- El usuario de BD `proftpd` solo puede conectar desde la IP de `ftp-srv` y solo tiene `SELECT` y `UPDATE` sobre `ftpdb.ftpusers`.
- El puerto 3306 solo está abierto para el Security Group del servidor FTP.
