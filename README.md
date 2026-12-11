# Pewma Arcade — Arquitectura Cloud Altamente Disponible en AWS

* **Autora:** Arianny Luna Aquino
* **Asignatura:** CCY0010 — Soluciones Cloud (Evaluación Final Transversal)
* **Plataforma:** AWS Academy Learner Lab · Región `us-east-1` (Norte de Virginia)
* **Prefijos de recursos:** `pewma-al-` (capa de red y base de datos) y `pewma-ala-` (capa de cómputo, balanceo, seguridad de aplicación y almacenamiento S3)

---

## 1. Descripción de la Plataforma

**Pewma Arcade** es la plataforma web de lanzamiento (versión 1.0) de **Pewma Games SpA**, diseñada sobre una **arquitectura de tres capas** altamente disponible, tolerante a fallos y escalable horizontalmente en **Amazon Web Services (AWS)**:

1. **Capa Web / Entrada:** Un Application Load Balancer público (`pewma-ala-alb`) distribuye el tráfico HTTP entre dos zonas de disponibilidad (`us-east-1a` y `us-east-1b`).
2. **Capa de Aplicación / Cómputo:** Un Auto Scaling Group (`pewma-ala-asg`) gestiona instancias EC2 (`pewma-ala-arcade`) en subredes públicas que ejecutan Apache (`httpd`) con el juego 2048 y registran cada arranque en la base de datos.
3. **Capa de Datos y Almacenamiento:** Una base de datos relacional Amazon RDS PostgreSQL Multi-AZ (`pewma-al-db`) aislada en subredes privadas (*Kuyen*), complementada con un bucket privado en Amazon S3 (`pewma-ala-arcade`) para los archivos del juego y AWS Secrets Manager para la gestión segura de credenciales.

---

## 2. Archivos Incluidos en el Repositorio

* `README.md`: Documentación general de la plataforma, identificación, convenciones de nomenclatura, inventario de recursos y flujos de red.
* `user-data.sh`: Script de aprovisionamiento automático ejecutado por las instancias EC2 al iniciar.
* `arquitectura-pewma-arcade.png`: Diagrama de arquitectura de tres capas exportado en alta resolución.
* `arquitectura-pewma-arcade.drawio`: Archivo fuente editable del diagrama de arquitectura.

---

## 3. Inventario de Recursos Desplegados (`us-east-1`)

| Capa / Servicio | Nombre del Recurso | Especificación / CIDR | Descripción |
| :--- | :--- | :--- | :--- |
| **Red (VPC)** | `pewma-al-vpc` | `10.0.0.0/16` | Red virtual privada aislada |
| **Subred Pública 1** | `pewma-al-subnet-public1-us-east-1a` | `10.0.0.0/20` (`us-east-1a`) | Aloja nodo ALB y EC2 con IPv4 pública |
| **Subred Pública 2** | `pewma-al-subnet-public2-us-east-1b` | `10.0.16.0/20` (`us-east-1b`) | Aloja nodo ALB y EC2 con IPv4 pública |
| **Subred Privada 1** | `pewma-al-subnet-private1-us-east-1a` | `10.0.128.0/20` (`us-east-1a`) | Capa de datos aislada sin salida a Internet |
| **Subred Privada 2** | `pewma-al-subnet-private2-us-east-1b` | `10.0.144.0/20` (`us-east-1b`) | Capa de datos aislada sin salida a Internet |
| **Internet Gateway** | `pewma-al-igw` | Adjunto a `pewma-al-vpc` | Entrada y salida hacia Internet |
| **Tabla Rutas Pública** | `pewma-al-rtb-public` | `0.0.0.0/0 -> pewma-al-igw` | Asociada a ambas subredes públicas |
| **Tablas Rutas Privadas** | `pewma-al-rtb-private1-us-east-1a`<br>`pewma-al-rtb-private2-us-east-1b` | Rutas locales + `pewma-al-vpce-s3` | Sin ruta `0.0.0.0/0` (aislamiento total) |
| **VPC Endpoint S3** | `pewma-al-vpce-s3` | Gateway (`com.amazonaws.us-east-1.s3`) | Asociado a las 2 tablas de rutas privadas |
| **Load Balancer** | `pewma-ala-alb` | Application Load Balancer (IPv4) | *Internet-facing*, listener `HTTP 80` |
| **Target Group** | `pewma-ala-tg` | Instancias, `HTTP 80` | Health check `GET /` cada `30 s` |
| **Launch Template** | `pewma-ala-lt` | `t3.micro` · Amazon Linux 2023 | Incluye `user-data.sh` y `LabInstanceProfile` |
| **Auto Scaling Group** | `pewma-ala-asg` | Mín: `2` · Deseada: `2` · Máx: `4` | Escalado *Target Tracking* CPU al `50%` |
| **Cómputo EC2** | `pewma-ala-arcade` (*Trapial*) | `t3.micro` · IPv4 pública | Apache `httpd` + cliente `psql` + AWS CLI |
| **DB Subnet Group** | `pewma-al-db-subnets` | Subredes privadas `1a` y `1b` | Segmento de red para RDS Multi-AZ |
| **Base de Datos RDS** | `pewma-al-db` | PostgreSQL · `db.t3.micro` · Multi-AZ | Almacenamiento `gp3` `20 GiB` cifrado, retención 7 días |
| **Almacenamiento S3** | `pewma-ala-arcade` | Bucket privado + Versionado | *Block Public Access* activo, sin bucket policy |
| **Seguridad e IAM** | `LabInstanceProfile` / Secrets Manager | Rol `LabRole` + secreto RDS | Acceso sin credenciales estáticas en código |

---

## 4. Seguridad Encadenada y Flujos de Red

1. **Seguridad por capas (Security Groups encadenados):**
   * `pewma-ala-sg-alb`: Permite tráfico `HTTP (TCP 80)` desde `0.0.0.0/0` hacia el balanceador.
   * `pewma-ala-sg-app`: Permite tráfico `HTTP (TCP 80)` únicamente desde `pewma-ala-sg-alb`.
   * `pewma-al-sg-db`: Permite conexiones `PostgreSQL (TCP 5432)` únicamente desde `pewma-ala-sg-app`, dejando la base de datos completamente inaccesible desde Internet.
2. **Aprovisionamiento al arrancar (`user-data.sh`):**
   * Cada instancia EC2 descarga los archivos del juego desde `s3://pewma-ala-arcade` (`HTTPS / TCP 443` a través de `pewma-al-igw` según la tabla pública `pewma-al-rtb-public`), recupera la contraseña de PostgreSQL en memoria desde **AWS Secrets Manager** usando `LabInstanceProfile` y registra su arranque en `pewma-al-db` (`TCP 5432`).
3. **Alta disponibilidad y evolución propuesta:**
   * `pewma-al-db` mantiene replicación síncrona Multi-AZ con conmutación automática ante fallos, mientras que `pewma-ala-asg` reemplaza automáticamente cualquier instancia no saludable.
   * Como mejora futura (*Parte E.4*), se proyecta incorporar **Amazon CloudFront** (*Mawün*) con **Origin Access Control (OAC)** delante de `pewma-ala-alb` y `pewma-ala-arcade` (S3) para reducir latencia en ubicaciones de borde.
