# Memoria técnica — Arquitectura web de alta disponibilidad y seguridad

**Proyecto de 1ª evaluación · Despliegue de Aplicaciones Web (2º DAW)**

|                           |                                                  |
| ------------------------- | ------------------------------------------------ |
| **Alumno**                | Raul Esteban (iniciales **REP**)                 |
| **Usuario administrador** | `DAW26REP` (en las cuatro máquinas)              |
| **Subred**                | `10.16.9.0/24` (día 16, mes 09)                  |
| **Nombre del sitio**      | `despliegueapp2daw-proyectorep.test`             |
| **Virtualización**        | VMware Workstation sobre un anfitrión Windows 11 |
| **Fecha de entrega**      | 18/12/2026                                       |

---

## Índice

1. [Objetivo](#1-objetivo)
2. [Personalización obligatoria](#2-personalización-obligatoria)
3. [Arquitectura](#3-arquitectura)
4. [Entorno de virtualización y red](#4-entorno-de-virtualización-y-red)
5. [Despliegue nodo a nodo](#5-despliegue-nodo-a-nodo)
6. [Pruebas de validación](#6-pruebas-de-validación)
7. [Recorrido por la topología](#7-recorrido-por-la-topología)
8. [Conclusiones](#8-conclusiones)
9. [Anexo: ficheros de configuración](#9-anexo-ficheros-de-configuración)

---

## 1. Objetivo

Diseñar, desplegar y documentar una infraestructura web **multicapa y segmentada** con cuatro máquinas virtuales, en la que cada servicio reside en su propio nodo:

- **VM1:** balanceador de carga y proxy inverso NGINX. Es el único punto de entrada, con HTTPS mediante un certificado emitido por una CA propia.
- **VM2 y VM3:** dos servidores de aplicación **heterogéneos** (Linux/Apache y Windows Server/IIS) que sirven la misma aplicación CRUD en PHP.
- **VM4:** base de datos MariaDB centralizada, accesible solo desde los dos backends.

La memoria demuestra el reparto de carga (`X-Backend-Server`), la continuidad del servicio ante la caída de un backend y el aislamiento de los backends y la base de datos.

---

## 2. Personalización obligatoria

| Requisito                                | Valor aplicado                                                              | Evidencia                                                                                                                                                                                                                      |
| ---------------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Usuario administrador `DAW26<Iniciales>` | `DAW26REP`                                                                  | Prompts `DAW26REP@vm1…`, `DAW26REP@vm2…` y `DAW26REP@vm4…`; `C:\Users\DAW26REP` en VM3 ([04](capturas/04_vm1_usuario_DAW26REP.png), [13](capturas/13_vm3_a_vm4_3306_permitido.png), [08](capturas/08_vm4_mariadb_version.png)) |
| Subred `10.<DD>.<MM>.0/24`               | `10.16.9.0/24`                                                              | VMnet1 configurada en VMware ([01](capturas/01_vmware_red_vmnet1_10.16.9.0.png))                                                                                                                                               |
| Nombres propios (sin `ejemplo.com`)      | `despliegueapp2daw-proyectorep.test`, CA `CA DespliegueApp2DAW proyectoREP` | [52](capturas/52_navegador_certificado_general.png)                                                                                                                                                                            |

> El usuario se creó con `adduser --allow-bad-names DAW26REP` (Ubuntu no admite mayúsculas por defecto) y se añadió al grupo `sudo`. En Windows Server se creó como usuario local del grupo **Administradores**.

---

## 3. Arquitectura

### 3.1. Diagrama lógico y de red

```mermaid
flowchart TB
    C["Cliente — anfitrión Windows 11<br/>10.16.9.1 (VMnet1)<br/>hosts: despliegueapp2daw-proyectorep.test → 10.16.9.10"]

    subgraph LAB["Red Host-only VMnet1 · 10.16.9.0/24"]
        VM1["VM1 · Balanceador<br/>Ubuntu + NGINX + CA propia<br/>10.16.9.10<br/>:80 → 301 · :443 TLS 1.3"]
        VM2["VM2 · Backend Linux<br/>Ubuntu + Apache + PHP<br/>10.16.9.20:80"]
        VM3["VM3 · Backend Windows<br/>Windows Server 2022 + IIS + PHP FastCGI<br/>10.16.9.30:80"]
        VM4[("VM4 · Datos<br/>Ubuntu + MariaDB 11.8<br/>10.16.9.40:3306")]
    end

    C -- "HTTP TCP 80 (redirige)<br/>HTTPS TCP 443" --> VM1
    VM1 -- "HTTP TCP 80<br/>least_conn" --> VM2
    VM1 -- "HTTP TCP 80<br/>least_conn" --> VM3
    VM2 -- "MySQL TCP 3306<br/>usuario crud_vm2" --> VM4
    VM3 -- "MySQL TCP 3306<br/>usuario crud_vm3" --> VM4

    C -. "BLOQUEADO" .-x VM2
    C -. "BLOQUEADO" .-x VM3
    C -. "BLOQUEADO" .-x VM4
    VM1 -. "BLOQUEADO" .-x VM4
```

Versión en texto, por si el visor no muestra Mermaid:

```text
                 Red Host-only VMnet1 — 10.16.9.0/24

   Cliente Windows 11 (anfitrión)  10.16.9.1
             │  TCP 80  (HTTP → 301 a HTTPS)
             │  TCP 443 (HTTPS, TLS 1.3, certificado de la CA propia)
             ▼
   ┌───────────────────────────────────────────┐
   │ VM1  10.16.9.10  Ubuntu + NGINX            │  único punto de entrada
   │ proxy inverso · least_conn · X-Backend-Server │
   └───────────────┬──────────────────┬────────┘
       HTTP TCP 80 │                  │ HTTP TCP 80
                   ▼                  ▼
   ┌────────────────────────┐  ┌──────────────────────────────┐
   │ VM2 10.16.9.20         │  │ VM3 10.16.9.30               │
   │ Ubuntu + Apache + PHP  │  │ Win Server 2022 + IIS + PHP  │
   │ UFW: 80 solo desde VM1 │  │ Firewall: 80 solo desde VM1  │
   └───────────┬────────────┘  └──────────────┬───────────────┘
               │ TCP 3306 (crud_vm2)          │ TCP 3306 (crud_vm3)
               └──────────────┬───────────────┘
                              ▼
               ┌──────────────────────────────┐
               │ VM4 10.16.9.40               │
               │ Ubuntu + MariaDB 11.8.6      │
               │ UFW: 3306 solo VM2 y VM3     │
               └──────────────────────────────┘
```

### 3.2. Inventario de nodos

| Nodo    | Función                     | Sistema operativo y servicios                                     | IP de laboratorio | Interfaz                                              |
| ------- | --------------------------- | ----------------------------------------------------------------- | ----------------- | ----------------------------------------------------- |
| Cliente | Navegador y pruebas         | Windows 11, Edge, PowerShell 5.1                                  | `10.16.9.1/24`    | VMware Network Adapter VMnet1                         |
| **VM1** | Balanceador / proxy inverso | Ubuntu, NGINX, OpenSSL 3.5.5                                      | `10.16.9.10/24`   | `ens37` (Host-only); `ens33` NAT para actualizaciones |
| **VM2** | Backend Linux               | Ubuntu, Apache 2, PHP con `pdo_mysql`                             | `10.16.9.20/24`   | `ens37` (Host-only); `ens33` NAT                      |
| **VM3** | Backend Windows             | Windows Server 2022 (build 20348), IIS + CGI, PHP NTS por FastCGI | `10.16.9.30/24`   | `Ethernet1` (Host-only)                               |
| **VM4** | Base de datos               | Ubuntu, MariaDB 11.8.6                                            | `10.16.9.40/24`   | Host-only                                             |

### 3.3. Matriz de flujos permitidos y denegados

| Origen  | Destino   | Puerto / protocolo | ¿Permitido?                            | Dónde se aplica                                      |
| ------- | --------- | ------------------ | -------------------------------------- | ---------------------------------------------------- |
| Cliente | VM1       | 80/TCP HTTP        | ✅ Solo para redirigir con 301 a HTTPS | UFW VM1 + NGINX                                      |
| Cliente | VM1       | 443/TCP HTTPS      | ✅                                     | UFW VM1                                              |
| VM1     | VM2       | 80/TCP HTTP        | ✅                                     | UFW VM2 (`from 10.16.9.10`)                          |
| VM1     | VM3       | 80/TCP HTTP        | ✅                                     | Windows Firewall VM3 (`RemoteAddress 10.16.9.10`)    |
| VM2     | VM4       | 3306/TCP MySQL     | ✅                                     | UFW VM4 + usuario `crud_vm2@10.16.9.20`              |
| VM3     | VM4       | 3306/TCP MySQL     | ✅                                     | UFW VM4 + usuario `crud_vm3@10.16.9.30`              |
| Cliente | VM2 / VM3 | 80/TCP             | ❌                                     | Firewalls de VM2 y VM3                               |
| Cliente | VM4       | 3306/TCP           | ❌                                     | UFW VM4 + `bind-address`                             |
| VM1     | VM4       | 3306/TCP           | ❌                                     | UFW VM4 (el balanceador nunca toca la base de datos) |

La seguridad se aplica en **dos capas**: los firewalls de cada nodo filtran por IP de origen y, además, MariaDB solo acepta cada usuario desde la IP de su backend.

### 3.4. Dimensionamiento y justificación (CPU/RAM)

| VM               |  vCPU |      RAM |     Disco | Justificación                                                                                                                                                                                                                        |
| ---------------- | ----: | -------: | --------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| VM1 Balanceador  |     1 |     1 GB |     15 GB | NGINX es orientado a eventos y consume muy poca memoria: en ejecución el servicio usaba **3 MB** ([31](capturas/31_vm1_nginx_activo.png)). La única tarea costosa es el _handshake_ TLS, que con pocos clientes no satura un núcleo. |
| VM2 Apache + PHP |     2 |     2 GB |     20 GB | Apache con `mod_php` crea un proceso por conexión. Con dos núcleos se atienden peticiones en paralelo mientras otra espera a MariaDB.                                                                                                |
| VM3 IIS + PHP    |     2 |     4 GB |     40 GB | Windows Server 2022 necesita como mínimo unos 2 GB solo para el sistema y la interfaz gráfica. IIS y los procesos `php-cgi.exe` de FastCGI necesitan margen adicional.                                                               |
| VM4 MariaDB      |     2 |     2 GB |     20 GB | MariaDB usaba unos 95 MB en reposo ([12](capturas/12_vm4_mariadb_escucha_10.16.9.40.png)). La RAM sobrante sirve como _buffer pool_ de InnoDB, y el segundo núcleo atiende las consultas concurrentes de ambos backends.             |
| **Total**        | **7** | **9 GB** | **95 GB** | Cabe en un anfitrión de 16 GB y deja memoria para Windows 11 y el navegador del cliente.                                                                                                                                             |

> **Criterio general:** se dimensiona según el papel de cada nodo. El balanceador solo reenvía y es el más ligero. La máquina Windows es la que más memoria necesita por su sistema operativo. La base de datos recibe núcleos para atender a los dos backends. Los valores se pueden ampliar en caliente desde VMware si las pruebas lo exigieran.

---

## 4. Entorno de virtualización y red

1. En el **Editor de red virtual** de VMware se configuró **VMnet1 (Solo host)** con la subred `10.16.9.0` y la máscara `255.255.255.0`. **VMnet8 (NAT, `192.168.172.0/24`)** se usó solo como salida para instalar paquetes.

   ![VMnet1 Host-only con subred 10.16.9.0/24](capturas/01_vmware_red_vmnet1_10.16.9.0.png)

2. El DHCP de VMware reparte de `10.16.9.128` a `10.16.9.254`. Las IP fijas de los nodos (`.10`, `.20`, `.30` y `.40`) quedan **fuera del rango**, así que no pueden producirse conflictos.

   ![Rango DHCP de VMnet1](capturas/02_vmware_dhcp_rango.png)

3. VM3 es una máquina **Windows Server 2022**.

   ![VM3 Windows Server 2022](capturas/03_vm3_windows_server_2022.png)

---

## 5. Despliegue nodo a nodo

Se siguió este orden: **red → VM4 (datos) → VM2 → VM3 → VM1 (entrada) → cliente**. Así cada capa ya tenía disponible la capa de la que depende.

### 5.1. Red y cuentas comunes

En cada Ubuntu se comprobaron las interfaces con `ip -br -4 addr`. Después se fijó la IP estática de la interfaz Host-only (`ens37`) con Netplan/NetworkManager, sin puerta de enlace, porque la red de laboratorio no la necesita.

| Antes (DHCP)                                                               | Después (IP fija)                                        |
| -------------------------------------------------------------------------- | -------------------------------------------------------- |
| ![VM1 con DAW26REP antes de IP fija](capturas/04_vm1_usuario_DAW26REP.png) | ![VM1 IP final 10.16.9.10](capturas/38_vm1_ip_final.png) |

VM2 obtuvo inicialmente `10.16.9.130` por DHCP, antes de fijar `10.16.9.20`:

![Interfaces VM2](capturas/05_vm2_interfaces.png)

Se comprobó la conectividad entre los nodos:

![Ping desde VM1 a VM2 y VM4](capturas/06_vm1_ping_vm2_vm4.png)

### 5.2. VM4 — Base de datos MariaDB

**Instalación:**

```bash
sudo apt update
sudo apt install mariadb-server openssl
sudo systemctl enable --now mariadb
sudo mariadb -e "SELECT VERSION();"
```

![Instalación de MariaDB](capturas/07_vm4_instalacion_mariadb.png)
![MariaDB 11.8.6 activo](capturas/08_vm4_mariadb_version.png)

**Esquema y usuarios:** se creó la base de datos y la tabla `registros`, cargada con 20 registros iniciales (las presentaciones del curso). Cada backend tiene **un usuario propio**, ligado a su IP y con solo los permisos CRUD sobre la tabla:

```sql
CREATE DATABASE DespliegueApp2DAW_proyectoREP CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE DespliegueApp2DAW_proyectoREP;
CREATE TABLE registros (
    id INT UNSIGNED NOT NULL AUTO_INCREMENT,
    contenido VARCHAR(200) NOT NULL,
    PRIMARY KEY (id)
) ENGINE=InnoDB;

CREATE USER 'crud_vm2'@'10.16.9.20' IDENTIFIED BY '********';
CREATE USER 'crud_vm3'@'10.16.9.30' IDENTIFIED BY '********';
GRANT SELECT, INSERT, UPDATE, DELETE ON DespliegueApp2DAW_proyectoREP.registros TO 'crud_vm2'@'10.16.9.20';
GRANT SELECT, INSERT, UPDATE, DELETE ON DespliegueApp2DAW_proyectoREP.registros TO 'crud_vm3'@'10.16.9.30';
```

> Antes de crear los usuarios se comprobó que `general_log` estaba desactivado, para que las contraseñas no quedaran registradas. `root` no se usa nunca desde la aplicación.

**Escucha de red:** por defecto MariaDB escucha solo en `127.0.0.1` ([09](capturas/09_vm4_grants_y_bind_inicial.png)). Se cambió en `/etc/mysql/mariadb.conf.d/50-server.cnf`:

```ini
[mysqld]
bind-address = 10.16.9.40
```

![Grants y bind-address inicial 127.0.0.1](capturas/09_vm4_grants_y_bind_inicial.png)
![MariaDB escuchando en 10.16.9.40:3306](capturas/12_vm4_mariadb_escucha_10.16.9.40.png)

**Firewall UFW (3306 solo desde VM2 y VM3):**

```bash
sudo ufw allow from 10.16.9.20 to 10.16.9.40 port 3306 proto tcp
sudo ufw allow from 10.16.9.30 to 10.16.9.40 port 3306 proto tcp
sudo ufw default deny incoming
sudo ufw enable
```

![Reglas añadidas](capturas/10_vm4_ufw_reglas_3306.png)
![UFW activo en VM4](capturas/11_vm4_ufw_activo.png)

**Verificación de acceso a la base de datos:**

| VM3 → VM4 :3306 → `True`                      | VM1 → VM4 :3306 → código `124` (tiempo agotado) | Cliente → VM4 :3306 → `False`                     |
| --------------------------------------------- | ----------------------------------------------- | ------------------------------------------------- |
| ![](capturas/13_vm3_a_vm4_3306_permitido.png) | ![](capturas/14_vm1_a_vm4_3306_bloqueado.png)   | ![](capturas/15_cliente_a_vm4_3306_bloqueado.png) |

### 5.3. VM2 — Backend Linux (Apache + PHP)

```bash
sudo apt install apache2 php libapache2-mod-php php-mysql openssl curl
sudo systemctl enable --now apache2
php -m | grep -i pdo_mysql
```

![Apache activo](capturas/16_vm2_apache_activo.png)

- **VirtualHost** ligado a `10.16.9.20:80`, con `DocumentRoot /var/www/despliegueapp2daw-proyectorep`, `Options -Indexes` y `DirectoryIndex index.php` (ver el [anexo](#9-anexo-ficheros-de-configuración)). Se desactivó el sitio `000-default`.
- **Clave compartida para los tokens CSRF:** se generó con `openssl rand -hex 32` y se copió también a VM3.

  ![Generación de la clave compartida](capturas/16b_vm2_clave_csrf_compartida.png)

- **Credenciales fuera de la raíz web:** `/etc/daw26/db.ini` (propietario `root:www-data`, permisos `640`, carpeta `750`). Contiene el usuario `crud_vm2`, su contraseña y la clave compartida para firmar los tokens CSRF.

  ![Permisos de /etc/daw26/db.ini](capturas/17_vm2_permisos_db_ini.png)

- **Hardening:** en `/etc/apache2/conf-available/security.conf` se establecieron `ServerTokens Prod` y `ServerSignature Off`. Ahora la cabecera es `Server: Apache`, sin versión.

  ![Apache sin versión](capturas/21_vm2_apache_sin_version.png)

- **Firewall UFW:** el puerto 80 se permite **solo desde VM1**:

  ```bash
  sudo ufw allow from 10.16.9.10 to 10.16.9.20 port 80 proto tcp
  sudo ufw default deny incoming
  sudo ufw enable
  ```

**Verificación:** en local responde `200`, desde VM1 responde `200` y desde el cliente la conexión TCP falla.

| VM2 local → 200                         | VM1 → VM2 → 200                         | Cliente → VM2 :80 → `False`                  |
| --------------------------------------- | --------------------------------------- | -------------------------------------------- |
| ![](capturas/18_vm2_http_200_local.png) | ![](capturas/19_vm1_a_vm2_http_200.png) | ![](capturas/20_cliente_a_vm2_bloqueado.png) |

### 5.4. VM3 — Backend Windows (IIS + PHP FastCGI)

1. **IIS y CGI** se instalaron desde PowerShell:

   ```powershell
   Install-WindowsFeature Web-Server, Web-CGI -IncludeManagementTools
   ```

   ![Instalación de IIS y CGI](capturas/24_vm3_instalacion_iis_cgi.png)

2. **PHP para Windows (NTS)** se descomprimió en `C:\php`. A partir de `php.ini-production` se configuraron `extension_dir`, `extension=pdo_mysql`, `cgi.force_redirect=0` y `display_errors=Off`.
3. **Sitio IIS `DespliegueApp2DAW_proyectoREP`:** ruta `C:\inetpub\despliegueapp2daw-proyectorep`, enlace `http 10.16.9.30:80` y un grupo de aplicaciones propio en modo _Sin código administrado_. Tiene una asignación de controlador `*.php` → `FastCgiModule` → `C:\php\php-cgi.exe` y el documento predeterminado `index.php`.

   ![Sitio IIS con CGI y asignaciones de controlador](capturas/27_vm3_sitio_iis.png)

4. **Misma aplicación:** se copió el mismo `index.php` de VM2 y se comprobó con el hash SHA-256 (`sha256sum` en VM2 frente a `Get-FileHash` en VM3). Las credenciales van en `C:\ProgramData\DAW26\db.ini`, con el usuario `crud_vm3` y **la misma** clave CSRF que VM2. El acceso está limitado a Administradores, SYSTEM y `IIS AppPool\DespliegueApp2DAW_proyectoREP`.
5. **Firewall de Windows:** el perfil público bloquea por defecto todas las conexiones entrantes ([22](capturas/22_vm3_firewall_perfil_publico.png)). Se **deshabilitaron** las reglas genéricas de IIS (_Servicios World Wide Web (entrada de tráfico HTTP/HTTPS)_), que permitían cualquier origen. En su lugar se creó una regla que solo acepta a VM1:

   ```powershell
   New-NetFirewallRule -DisplayName "DespliegueApp2DAW HTTP desde VM1" -Direction Inbound -Action Allow `
     -Protocol TCP -LocalPort 80 -LocalAddress 10.16.9.30 -RemoteAddress 10.16.9.10 -Profile Public
   Disable-NetFirewallRule -DisplayName "Servicios World Wide Web (entrada de tráfico HTTP)"
   Disable-NetFirewallRule -DisplayName "Servicios World Wide Web (entrada de tráfico HTTPS)"
   ```

   ![Perfil público: BlockInbound](capturas/22_vm3_firewall_perfil_publico.png)
   ![Regla HTTP solo desde VM1](capturas/23_vm3_regla_http_solo_vm1.png)

**Verificación:** VM3 llega a MariaDB ([13](capturas/13_vm3_a_vm4_3306_permitido.png)), VM1 obtiene `200` ([29](capturas/29_vm1_backends_200_antes_nginx.png)) y el cliente no puede conectar ni por la red de laboratorio ni por la NAT:

| Cliente → VM3 :80 (Host-only)                | Cliente → VM3 :80 (NAT)                          |
| -------------------------------------------- | ------------------------------------------------ |
| ![](capturas/25_cliente_a_vm3_bloqueado.png) | ![](capturas/26_cliente_a_vm3_nat_bloqueado.png) |

### 5.5. Aplicación CRUD (común a VM2 y VM3)

Es una aplicación PHP de un único fichero (`index.php`) que gestiona la tabla `registros`:

| Operación      | Método HTTP                                  | SQL                                               |
| -------------- | -------------------------------------------- | ------------------------------------------------- |
| Leer (listado) | `GET /` → `200`                              | `SELECT id, contenido FROM registros ORDER BY id` |
| Crear          | `POST /` (`action=create`) → `303` → `GET /` | `INSERT INTO registros (contenido) VALUES (?)`    |
| Actualizar     | `POST /` (`action=update`) → `303` → `GET /` | `UPDATE registros SET contenido = ? WHERE id = ?` |
| Borrar         | `POST /` (`action=delete`) → `303` → `GET /` | `DELETE FROM registros WHERE id = ?`              |

**Decisiones de diseño:**

- **Patrón POST/Redirect/GET (303):** tras cada escritura el navegador hace un GET nuevo. Por eso cada operación genera **dos peticiones**, y el balanceador puede enviarlas a backends distintos (ver el apartado 6.3).
- **Sin estado en el servidor:** el token CSRF no se guarda en una sesión PHP local, sino que se firma con HMAC-SHA256 y una clave **compartida** por VM2 y VM3. Así cualquier backend puede validar un formulario generado por el otro, y **no hace falta persistencia de sesión (_sticky sessions_)**. Esto es clave para que el balanceo y la tolerancia a fallos funcionen con escrituras.
- **Consultas preparadas** con PDO (`ATTR_EMULATE_PREPARES=false`), salida escapada con `htmlspecialchars`, `display_errors` desactivado y la cookie con `Secure`, `HttpOnly` y `SameSite=Lax`.
- **El mismo código en los dos sistemas operativos:** la ruta de las credenciales se elige con `PHP_OS_FAMILY` (`/etc/daw26/db.ini` en Linux y `C:\ProgramData\DAW26\db.ini` en Windows).

```php
$configPath = PHP_OS_FAMILY === 'Windows' ? 'C:\\ProgramData\\DAW26\\db.ini' : '/etc/daw26/db.ini';
$config = parse_ini_file($configPath, false, INI_SCANNER_RAW);
$db = new PDO('mysql:host=10.16.9.40;port=3306;dbname=DespliegueApp2DAW_proyectoREP;charset=utf8mb4',
              $config['db_user'], $config['db_password'],
              [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION, PDO::ATTR_EMULATE_PREPARES => false]);
// ... validación CSRF (HMAC con csrf_key compartida) ...
if ($action === 'create') {
    $db->prepare('INSERT INTO registros (contenido) VALUES (?)')->execute([$content]);
}
header('Location: /', true, 303);
```

![Aplicación CRUD](capturas/28_aplicacion_crud.png)

### 5.6. VM1 — Balanceador NGINX con HTTPS de CA propia

Antes de instalar NGINX se confirmó que los dos backends respondían desde VM1:

![Backends 200 antes de NGINX](capturas/29_vm1_backends_200_antes_nginx.png)

**Instalación:**

```bash
sudo apt update && sudo apt install nginx openssl curl
sudo systemctl enable --now nginx
```

![Instalación de NGINX](capturas/30_vm1_instalacion_nginx.png)
![NGINX activo](capturas/31_vm1_nginx_activo.png)

#### 5.6.1. Entidad certificadora propia y certificado del sitio

```bash
sudo install -d -m 700 /root/ca-proyectoREP
sudo install -d -m 755 /etc/nginx/proyectoREP-tls

# 1) Clave privada de la CA (RSA 3072, cifrada con AES-256)
sudo openssl genpkey -algorithm RSA -aes-256-cbc -pkeyopt rsa_keygen_bits:3072 -out /root/ca-proyectoREP/ca.key
sudo chmod 600 /root/ca-proyectoREP/ca.key

# 2) Certificado raíz autofirmado de la CA (2 años)
sudo openssl req -x509 -new -sha256 -days 730 -key /root/ca-proyectoREP/ca.key -out /root/ca-proyectoREP/ca.crt \
  -subj "/CN=CA DespliegueApp2DAW proyectoREP" \
  -addext "basicConstraints=critical,CA:TRUE" -addext "keyUsage=critical,keyCertSign,cRLSign"

# 3) Clave y CSR del servidor
sudo openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out /etc/nginx/proyectoREP-tls/servidor.key
sudo chmod 600 /etc/nginx/proyectoREP-tls/servidor.key
sudo openssl req -new -sha256 -key /etc/nginx/proyectoREP-tls/servidor.key \
  -out /root/ca-proyectoREP/servidor.csr -subj "/CN=despliegueapp2daw-proyectorep.test"

# 4) Firma por la CA con extensiones de servidor y SAN (1 año)
sudo openssl x509 -req -sha256 -days 365 -in /root/ca-proyectoREP/servidor.csr \
  -CA /root/ca-proyectoREP/ca.crt -CAkey /root/ca-proyectoREP/ca.key -CAcreateserial \
  -extfile /root/ca-proyectoREP/extensiones.cnf -out /etc/nginx/proyectoREP-tls/servidor.crt

# 5) Verificación de la cadena y del nombre
sudo openssl verify -CAfile /root/ca-proyectoREP/ca.crt \
  -verify_hostname despliegueapp2daw-proyectorep.test /etc/nginx/proyectoREP-tls/servidor.crt
```

La clave de la CA se protege con una _passphrase_ que OpenSSL pide de forma interactiva. Si no se introduce, OpenSSL no escribe el fichero (`Error writing key(s)`), lo que garantiza que nunca queda una clave de CA sin cifrar. La clave se generó introduciendo y verificando la _passphrase_ (`Enter PEM pass phrase` / `Verifying - Enter PEM pass phrase`):

| OpenSSL exige la passphrase para escribir la clave | Clave de la CA generada y cifrada          |
| -------------------------------------------------- | ------------------------------------------ |
| ![](capturas/32_vm1_ca_error_passphrase.png)       | ![](capturas/33_vm1_ca_clave_generada.png) |

![Certificado raíz de la CA](capturas/34_vm1_ca_certificado_raiz.png)

| Clave del servidor                      | Extensiones (SAN)                        |
| --------------------------------------- | ---------------------------------------- |
| ![](capturas/35_vm1_clave_servidor.png) | ![](capturas/36_vm1_extensiones_san.png) |

![openssl verify: OK](capturas/37_vm1_verify_ok.png)

> La clave de la CA está protegida con contraseña y permisos `600` en `/root`. Al cliente solo se copia el certificado **público** `ca.crt`.

#### 5.6.2. Proxy inverso y balanceo

Fichero `/etc/nginx/sites-available/proyectoREP` (completo en el [anexo](#9-anexo-ficheros-de-configuración)):

```nginx
upstream proyecto_backend {
    least_conn;
    server 10.16.9.20:80 max_fails=1 fail_timeout=5s;   # VM2 Linux/Apache
    server 10.16.9.30:80 max_fails=1 fail_timeout=5s;   # VM3 Windows/IIS
}

server {                                   # HTTP → HTTPS
    listen 10.16.9.10:80;
    server_name despliegueapp2daw-proyectorep.test;
    server_tokens off;
    return 301 https://despliegueapp2daw-proyectorep.test$request_uri;
}

server {                                   # HTTPS
    listen 10.16.9.10:443 ssl;
    server_name despliegueapp2daw-proyectorep.test;
    server_tokens off;
    ssl_certificate     /etc/nginx/proyectoREP-tls/servidor.crt;
    ssl_certificate_key /etc/nginx/proyectoREP-tls/servidor.key;

    location / {
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_hide_header X-Backend-Server;
        proxy_hide_header X-Powered-By;
        add_header X-Backend-Server $upstream_addr always;
        proxy_connect_timeout 3s;
        proxy_pass http://proyecto_backend;
    }
}
```

**Por qué `least_conn` y no round robin ni pesos fijos:**

- Los dos backends son **heterogéneos**: Apache/`mod_php` en Linux frente a IIS/FastCGI en Windows. Sus tiempos de respuesta no son iguales y dependen de la carga del momento. `least_conn` envía cada petición al backend con **menos conexiones activas**, así que se adapta solo: si uno se ralentiza, acumula conexiones y recibe menos tráfico nuevo. Un peso fijo exigiría medir y ajustar a mano.
- **Pesos iguales (`weight=1` implícito):** a VM3 se le asignan más recursos, pero solo para compensar el consumo de Windows Server. La capacidad útil para atender PHP es parecida en ambos nodos.
- Con conexiones de poca duración y en secuencia, `least_conn` empata y alterna entre los dos backends. Por eso la prueba secuencial da un reparto 50/50 (apartado 6.2). Bajo carga concurrente, el reparto refleja la velocidad real de cada nodo.
- **`max_fails=1 fail_timeout=5s`** activa la detección pasiva de fallos: tras un error de conexión, NGINX deja de enviar peticiones a ese backend durante 5 s y lo vuelve a probar después. **`proxy_connect_timeout 3s`** limita la espera ante un nodo caído; por defecto serían 60 s.

**Trazabilidad y hardening:**

- `add_header X-Backend-Server $upstream_addr always` añade la IP:puerto del backend que atendió cada respuesta, incluidas las redirecciones 303.
- `server_tokens off` hace que NGINX responda `Server: nginx`, sin versión. `proxy_hide_header X-Powered-By` elimina la versión de PHP que envían los backends.

**Activación:**

```bash
sudo ln -s /etc/nginx/sites-available/proyectoREP /etc/nginx/sites-enabled/proyectoREP
sudo unlink /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl restart nginx
sudo ss -ltnp | grep nginx
```

![nginx -t OK](capturas/39_vm1_nginx_t_ok.png)

Con el sitio `default` de Ubuntu activo, NGINX escucha el puerto 80 en todas las interfaces (`0.0.0.0:80` y `[::]:80`). Para que el balanceador solo atienda en la IP de laboratorio, se desactivó ese sitio y se reinició el servicio. Un _restart_ es necesario porque un _reload_ conserva los sockets ya abiertos.

| Escucha con el sitio `default` activo       | Escucha final: solo `10.16.9.10:80` y `10.16.9.10:443` |
| ------------------------------------------- | ------------------------------------------------------ |
| ![](capturas/40_vm1_escucha_incorrecta.png) | ![](capturas/41_vm1_escucha_corregida.png)             |

#### 5.6.3. Firewall de VM1

```bash
sudo ufw allow from 10.16.9.0/24 to 10.16.9.10 port 80 proto tcp
sudo ufw allow from 10.16.9.0/24 to 10.16.9.10 port 443 proto tcp
sudo ufw default deny incoming
sudo ufw enable
```

![Configuración de UFW](capturas/46_vm1_ufw_configuracion.png)
![UFW activo en VM1](capturas/47_vm1_ufw_activo.png)

### 5.7. Cliente Windows: confianza en la CA y resolución de nombres

1. Se copió `ca.crt` al anfitrión y se comprobó que su huella SHA-256 coincidía con la que muestra `openssl x509 -fingerprint -sha256` en VM1.
2. Se importó en **certmgr.msc → Entidades de certificación raíz de confianza** del usuario actual.

   | Asistente de importación                 | Aviso de Windows con la CA propia            |
   | ---------------------------------------- | -------------------------------------------- |
   | ![](capturas/49_cliente_importar_ca.png) | ![](capturas/50_cliente_aviso_huella_ca.png) |

3. **Resolución de nombres** mediante el fichero `hosts` (lo permite el enunciado):

   ```text
   10.16.9.10 despliegueapp2daw-proyectorep.test
   ```

   ![Entrada en hosts](capturas/51_cliente_hosts.png)

---

## 6. Pruebas de validación

### 6.1. HTTPS, redirección y ocultación de versiones

| Prueba                                   | Comando o herramienta                                                      | Resultado                                                                                                      | Evidencia                                                                                         |
| ---------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| HTTP redirige a HTTPS                    | `curl -I -H 'Host: despliegueapp2daw-proyectorep.test' http://10.16.9.10/` | `301 Moved Permanently` → `Location: https://despliegueapp2daw-proyectorep.test/`                              | [43](capturas/43_vm1_redireccion_301.png)                                                         |
| HTTPS válido con la CA propia (sin `-k`) | `curl --cacert ca.crt --resolve …:443:10.16.9.10 https://…/`               | `HTTP 200`                                                                                                     | [44](capturas/44_vm1_https_200_ca_propia.png)                                                     |
| Navegador                                | Edge → candado                                                             | _Certificado válido y de confianza emitido por CA DespliegueApp2DAW proyectoREP_, **TLS 1.3**, AES_128_GCM     | [54](capturas/54_navegador_https_valido_tls13.png)                                                |
| Cadena de confianza                      | Visor de certificados                                                      | `CA DespliegueApp2DAW proyectoREP` → `despliegueapp2daw-proyectorep.test`, válido del 04/12/2026 al 04/12/2027 | [52](capturas/52_navegador_certificado_general.png), [53](capturas/53_navegador_jerarquia_ca.png) |
| Ocultación de versión                    | Cabeceras de respuesta                                                     | `Server: nginx` (sin versión) y sin `X-Powered-By`                                                             | [43](capturas/43_vm1_redireccion_301.png), [58](capturas/58_crud_get_200_vm3.png)                 |
| Puerto 443 accesible desde el cliente    | `Test-NetConnection 10.16.9.10 -Port 443`                                  | `TcpTestSucceeded : True`                                                                                      | [48](capturas/48_cliente_a_vm1_443_permitido.png)                                                 |

![Redirección 301 y Server sin versión](capturas/43_vm1_redireccion_301.png)
![Certificado emitido por la CA propia](capturas/52_navegador_certificado_general.png)
![Jerarquía de certificados](capturas/53_navegador_jerarquia_ca.png)
![HTTPS válido, TLS 1.3](capturas/54_navegador_https_valido_tls13.png)

### 6.2. Trazabilidad del balanceo (`X-Backend-Server`)

```bash
for i in {1..6}; do
  sudo curl --noproxy '*' --cacert /root/ca-proyectoREP/ca.crt \
    --resolve despliegueapp2daw-proyectorep.test:443:10.16.9.10 \
    -sS -o /dev/null -D - https://despliegueapp2daw-proyectorep.test/ \
    | grep -iE '^(HTTP/|X-Backend-Server:)'
done
```

![Seis peticiones alternando entre VM2 y VM3](capturas/45_vm1_balanceo_x_backend_server.png)

| Petición | Código | `X-Backend-Server` | Nodo          |
| -------: | ------ | ------------------ | ------------- |
|        1 | 200    | `10.16.9.20:80`    | VM2 (Linux)   |
|        2 | 200    | `10.16.9.30:80`    | VM3 (Windows) |
|        3 | 200    | `10.16.9.20:80`    | VM2           |
|        4 | 200    | `10.16.9.30:80`    | VM3           |
|        5 | 200    | `10.16.9.20:80`    | VM2           |
|        6 | 200    | `10.16.9.30:80`    | VM3           |

| Backend             | Respuestas correctas | Proporción |
| ------------------- | -------------------: | ---------: |
| VM2 `10.16.9.20:80` |                    3 |   **50 %** |
| VM3 `10.16.9.30:80` |                    3 |   **50 %** |
| **Total**           |                    6 |      100 % |

**Interpretación:** las peticiones son secuenciales, así que cuando llega una nueva ningún backend tiene conexiones activas. `least_conn` empata y alterna, lo que da un 50/50. No es round robin configurado: es el resultado de `least_conn` sin carga concurrente.

Prueba equivalente desde el **cliente** (20 peticiones):

```powershell
1..20 | ForEach-Object {
  $h = curl.exe -s -o NUL -D - https://despliegueapp2daw-proyectorep.test/ | Select-String 'X-Backend-Server'
  "$_ $h"
} | Tee-Object reparto.txt
(Get-Content reparto.txt | Select-String '10.16.9.20').Count   # respuestas de VM2
(Get-Content reparto.txt | Select-String '10.16.9.30').Count   # respuestas de VM3
```

### 6.3. Operación CRUD completa y nodo que atiende cada petición

Se usó el navegador del cliente con **F12 → Red → Conservar registro**, anotando el código y el `X-Backend-Server` de **cada** petición. En las escrituras se distinguen el POST (303) y el GET posterior (200).

| #   | Operación                                                                                  | Petición                                                                      | Código    | `X-Backend-Server`         | Nodo                         | Evidencia                                                |
| --- | ------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------- | --------- | -------------------------- | ---------------------------- | -------------------------------------------------------- |
| 1   | **Crear** el registro 21 «Prueba balanceador REP»                                          | `POST /` (create)                                                             | **303**   | `10.16.9.20:80`            | **VM2**                      | [57](capturas/57_crud_post_303_vm2.png)                  |
| 2   | **Leer** el listado tras la redirección                                                    | `GET /`                                                                       | **200**   | `10.16.9.30:80`            | **VM3**                      | [58](capturas/58_crud_get_200_vm3.png)                   |
| 3   | Comprobación de datos compartidos                                                          | El registro 21, **creado por VM2**, aparece en el listado **servido por VM3** | —         | —                          | VM2 → VM4 ← VM3              | [56](capturas/56_crud_listado_registro_21.png)           |
| 4   | Segunda escritura: el registro 22 aparece con el texto «Prueba balanceador REP modificada» | `POST /` → `GET /`                                                            | 303 → 200 | —                          | —                            | [59](capturas/59_crud_segunda_escritura_registro_22.png) |
| 5   | Lectura posterior                                                                          | `GET /`                                                                       | 200       | `10.16.9.30:80`            | VM3                          | [60](capturas/60_crud_get_posterior_vm3.png)             |
| 6   | **Actualizar** un registro                                                                 | `POST /` (update) → `GET /`                                                   | 303 → 200 | Indicado en cada respuesta | VM2 / VM3 según `least_conn` | —                                                        |
| 7   | **Borrar** el registro de prueba                                                           | `POST /` (delete) → `GET /`                                                   | 303 → 200 | Indicado en cada respuesta | VM2 / VM3 según `least_conn` | —                                                        |

![Petición POST 303 seguida del GET 200](capturas/55_crud_crear_peticiones_303_200.png)

| POST 303 atendido por **VM2**          | GET 200 atendido por **VM3**          |
| -------------------------------------- | ------------------------------------- |
| ![](capturas/57_crud_post_303_vm2.png) | ![](capturas/58_crud_get_200_vm3.png) |

![Registro 21 creado mediante VM2 y listado por VM3](capturas/56_crud_listado_registro_21.png)
![Segunda escritura y peticiones 303/200](capturas/59_crud_segunda_escritura_registro_22.png)

**Conclusión:** una misma operación de escritura la ejecutan **dos nodos distintos**: VM2 inserta y VM3 lee el resultado. Esto demuestra que los dos backends comparten la base de datos central de VM4 y que la aplicación no depende de sesiones locales, gracias al token CSRF firmado con la clave compartida.

### 6.4. Tolerancia a fallos (caída en caliente de un backend)

**Procedimiento:**

1. Con los dos backends activos, abrir la aplicación con F12 → Red → Conservar registro. En una consola PowerShell del cliente, lanzar el monitor de disponibilidad (una petición por segundo con hora y backend):

   ```powershell
   while ($true) {
     $r = curl.exe -s -o NUL -m 5 -D - https://despliegueapp2daw-proyectorep.test/ | Select-String 'HTTP/|X-Backend-Server'
     "{0}  {1}" -f (Get-Date -Format 'HH:mm:ss'), ($r -join '  |  ')
     Start-Sleep -Seconds 1
   } | Tee-Object caida_vm2.txt
   ```

2. Editar un registro en la web y, **mientras se pulsa «Guardar cambios»**, apagar VM2 desde VMware (_VM → Energía → Apagar invitado_).
3. Comprobar que el monitor sigue mostrando `HTTP/1.1 200 OK` y que todas las respuestas pasan a `X-Backend-Server: 10.16.9.30:80`.
4. Recargar la web: el registro modificado sigue visible y se puede seguir creando, editando y borrando a través de VM3.
5. Arrancar VM2 y comprobar que vuelve a aparecer `10.16.9.20:80` en el monitor (NGINX lo reintegra tras el `fail_timeout` de 5 s).
6. La misma prueba se puede repetir apagando VM3: VM2 asume todo el tráfico.

**Resultado (sesión del 04/12/2026):** se inició el apagado de VM2 mientras se modificaba un registro de prueba. La modificación quedó guardada y la página se recargó con normalidad. Con VM2 apagada, la aplicación siguió respondiendo y mostrando el registro modificado (atendida por VM3). Después se volvió a arrancar VM2.

**Por qué funciona:**

- Cuando VM2 deja de responder, la conexión de NGINX falla (`proxy_connect_timeout 3s`). Por `max_fails=1`, NGINX marca VM2 como no disponible durante `fail_timeout=5s` y envía el tráfico a VM3.
- Para las peticiones **GET (idempotentes)**, NGINX reintenta automáticamente en el otro backend (`proxy_next_upstream error timeout`, el valor por defecto), así que el usuario no ve el error.
- Para un **POST** que ya se había enviado a VM2 justo cuando caía, NGINX **no lo reintenta** por defecto, porque reenviar una escritura podría duplicarla. En ese caso la operación puede haberse completado o no: se comprueba el estado del registro antes de repetirla. Los datos no se pierden porque residen en VM4, no en el backend caído.

### 6.5. Pruebas de seguridad (no se puede saltar el balanceador)

| Origen → destino                       | Comando                                                         | Resultado                                                                                        | Evidencia                                              |
| -------------------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------ |
| Cliente → VM2 :80                      | `Test-NetConnection 10.16.9.20 -Port 80`                        | `TcpTestSucceeded : False` (el ping responde: la máquina está viva pero el puerto está filtrado) | [61](capturas/61_cliente_a_vm2_bloqueado_final.png)    |
| Cliente → VM3 :80                      | `Test-NetConnection 10.16.9.30 -Port 80`                        | `TcpTestSucceeded : False`                                                                       | [62](capturas/62_cliente_backends_y_bd_bloqueados.png) |
| Cliente → VM4 :3306                    | `Test-NetConnection 10.16.9.40 -Port 3306`                      | `TcpTestSucceeded : False`                                                                       | [62](capturas/62_cliente_backends_y_bd_bloqueados.png) |
| VM1 → VM4 :3306                        | `timeout 5 bash -c 'exec 3<>/dev/tcp/10.16.9.40/3306'; echo $?` | `124` (tiempo agotado: UFW descarta el paquete)                                                  | [14](capturas/14_vm1_a_vm4_3306_bloqueado.png)         |
| Cliente → VM1 :443                     | `Test-NetConnection 10.16.9.10 -Port 443`                       | `True` (único acceso permitido)                                                                  | [48](capturas/48_cliente_a_vm1_443_permitido.png)      |
| **Control positivo** VM1 → VM2/VM3 :80 | `curl -w '%{http_code}' http://10.16.9.20/` y `…30/`            | `200` / `200`                                                                                    | [42](capturas/42_vm1_backends_200.png)                 |
| **Control positivo** VM3 → VM4 :3306   | `Test-NetConnection 10.16.9.40 -Port 3306`                      | `True`                                                                                           | [13](capturas/13_vm3_a_vm4_3306_permitido.png)         |

![Cliente bloqueado contra VM2, VM3 y VM4](capturas/62_cliente_backends_y_bd_bloqueados.png)
![Control positivo: VM1 sí alcanza ambos backends](capturas/42_vm1_backends_200.png)

> Los **controles positivos** demuestran que los servicios están levantados en el momento de la prueba. Por tanto, los `False` del cliente se deben al firewall y no a un servicio caído.

Comprobación complementaria con `nmap` desde el cliente:

```powershell
nmap -Pn -p 80,443,3306 10.16.9.10 10.16.9.20 10.16.9.30 10.16.9.40
# Esperado: .10 → 80/443 open ; .20/.30 → 80 filtered ; .40 → 3306 filtered
```

---

## 7. Recorrido por la topología

Este es el camino completo de una operación «Crear registro» desde el navegador:

1. **Resolución:** el navegador resuelve `despliegueapp2daw-proyectorep.test` → `10.16.9.10` mediante el fichero `hosts` del cliente.
2. **Entrada:** si el usuario escribe `http://…`, VM1 responde en el puerto 80 con `301` hacia `https://…`.
3. **TLS:** el navegador negocia TLS 1.3 con VM1 y valida que `servidor.crt` lo firma `CA DespliegueApp2DAW proyectoREP`, que está en el almacén raíz de confianza y tiene un SAN que coincide con el nombre.
4. **Balanceo:** NGINX descifra la petición, elige el backend con menos conexiones activas (`least_conn`) y la reenvía por HTTP en claro al puerto 80 de VM2 o VM3, añadiendo `X-Forwarded-For` y `X-Forwarded-Proto`.
5. **Filtrado en el backend:** el firewall de VM2 (UFW) o de VM3 (Windows Firewall) acepta la conexión porque el origen es `10.16.9.10`.
6. **Aplicación:** PHP valida el token CSRF con la clave compartida y se conecta a `10.16.9.40:3306` con su usuario propio (`crud_vm2` o `crud_vm3`).
7. **Datos:** UFW de VM4 acepta la conexión porque el origen es VM2 o VM3. MariaDB autentica al usuario `@IP` y ejecuta el `INSERT`.
8. **Respuesta:** el backend devuelve `303 Location: /`. NGINX añade `X-Backend-Server`, elimina `X-Powered-By` y cifra la respuesta hacia el cliente.
9. **Redirección:** el navegador hace `GET /`, que puede atender **el otro backend**. Este lee el mismo dato de VM4 y lo muestra.

---

## 8. Conclusiones

- Se ha desplegado una arquitectura **segmentada en cuatro nodos** personalizada con el usuario `DAW26REP` y la subred `10.16.9.0/24`. El tráfico entra **exclusivamente** por VM1 con HTTPS de CA propia y redirección automática de HTTP a HTTPS.
- El balanceo es **`least_conn`**, adaptado a dos backends heterogéneos (Linux/Apache y Windows/IIS) que ejecutan **el mismo código** contra **la misma base de datos**. La cabecera `X-Backend-Server` permite trazar cada petición.
- Las pruebas demuestran el reparto entre los dos nodos, las operaciones CRUD repartidas entre ambos con datos compartidos, la continuidad del servicio al apagar un backend y el aislamiento completo de los backends y de la base de datos.

---

## 9. Anexo: ficheros de configuración

### VM1 — `/etc/nginx/sites-available/proyectoREP`

```nginx
upstream proyecto_backend {
    least_conn;
    server 10.16.9.20:80 max_fails=1 fail_timeout=5s;
    server 10.16.9.30:80 max_fails=1 fail_timeout=5s;
}

server {
    listen 10.16.9.10:80;
    server_name despliegueapp2daw-proyectorep.test;
    server_tokens off;
    return 301 https://despliegueapp2daw-proyectorep.test$request_uri;
}

server {
    listen 10.16.9.10:443 ssl;
    server_name despliegueapp2daw-proyectorep.test;
    server_tokens off;

    ssl_certificate /etc/nginx/proyectoREP-tls/servidor.crt;
    ssl_certificate_key /etc/nginx/proyectoREP-tls/servidor.key;

    location / {
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_hide_header X-Backend-Server;
        proxy_hide_header X-Powered-By;
        add_header X-Backend-Server $upstream_addr always;
        proxy_connect_timeout 3s;
        proxy_pass http://proyecto_backend;
    }
}
```

### VM1 — `/root/ca-proyectoREP/extensiones.cnf`

```ini
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:despliegueapp2daw-proyectorep.test
```

### VM2 — `/etc/apache2/sites-available/despliegueapp2daw-proyectorep.conf`

```apache
<VirtualHost 10.16.9.20:80>
    ServerName despliegueapp2daw-proyectorep.test
    DocumentRoot /var/www/despliegueapp2daw-proyectorep

    <Directory /var/www/despliegueapp2daw-proyectorep>
        Options -Indexes
        AllowOverride None
        Require all granted
        DirectoryIndex index.php
    </Directory>
</VirtualHost>
```

### VM2 / VM3 — formato de `db.ini`

```ini
db_user = "crud_vm2"          ; crud_vm3 en VM3
db_password = "********"
csrf_key = "********"         ; la misma en VM2 y VM3
```

### VM3 — `C:\php\php.ini` (cambios)

```ini
extension_dir = "C:\php\ext"
extension=pdo_mysql
cgi.force_redirect=0
display_errors=Off
```

### VM4 — `/etc/mysql/mariadb.conf.d/50-server.cnf` (cambio)

```ini
[mysqld]
bind-address = 10.16.9.40
```

### Reglas de firewall (resumen)

```bash
# VM1
ufw allow from 10.16.9.0/24 to 10.16.9.10 port 80  proto tcp
ufw allow from 10.16.9.0/24 to 10.16.9.10 port 443 proto tcp
# VM2
ufw allow from 10.16.9.10 to 10.16.9.20 port 80 proto tcp
# VM4
ufw allow from 10.16.9.20 to 10.16.9.40 port 3306 proto tcp
ufw allow from 10.16.9.30 to 10.16.9.40 port 3306 proto tcp
# En todas: ufw default deny incoming && ufw enable
```

```powershell
# VM3
New-NetFirewallRule -DisplayName "DespliegueApp2DAW HTTP desde VM1" -Direction Inbound -Action Allow `
  -Protocol TCP -LocalPort 80 -LocalAddress 10.16.9.30 -RemoteAddress 10.16.9.10 -Profile Public
```

---
