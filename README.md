# pewma-ala-eft
Scrip de arranque.

Plataforma cloud de 3 capas para lanzamiento de Pewma Arcade. 
Arianny Luna Aquino. pewma-ala

#Red (Amazon VPC)
VPC:pewma-al-vpc (vpc-02489ffb4d0668a5a, CIDR 10.0.0.0/16)

Subredes públicas: pewma-al-subnet-public1-us-east-1a (10.0.0.0/20) y pewma-al-subnet-public2-us-east-1b (10.0.16.0/20)

Subredes privadas: pewma-al-subnet-private1-us-east-1a (10.0.128.0/20) y pewma-al-subnet-private2-us-east-1b (10.0.144.0/20)

Tablas de enrutamiento: pewma-al-rtb-public, pewma-al-rtb-private1-us-east-1a y pewma-al-rtb-private2-us-east-1b

Conectividad: Internet Gateway (pewma-al-igw) y VPC Gateway Endpoint hacia S3 (pewma-al-vpce-s3)

#Seguridad (Security Groups)

Balanceador: pewma-al-sg-alb (HTTP puerto 80 desde 0.0.0.0/0)

Instancias web: pewma-al-sg-app (HTTP puerto 80 solo desde pewma-al-sg-alb)

Base de datos: pewma-al-sg-db (PostgreSQL puerto 5432 solo desde pewma-al-sg-app)

#Datos y Almacenamiento

DB Subnet Group: pewma-al-db-subnets (asociado a private1 y private2)

Base de datos RDS: pewma-al-db (PostgreSQL Multi-AZ, db.t3.micro, 20 GiB gp3 cifrado)

Secreto de credenciales: rds!db-155ff0ae-ab37-4570-9280-5f2d09e24b3f-ecmbtQ en AWS Secrets Manager

Bucket S3 privado: pewma-ala-arcade (con bloqueo de acceso público y versionado habilitado)   
