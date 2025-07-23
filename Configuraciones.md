-> Implementar pgAdmin para administrar postgrest desde la Web 

Instalar pgAdmin 4 en Ubuntu (modo web)

🧪 Probado en Ubuntu 20.04, 22.04, y 24.04
✅ 1. Actualiza tu sistema
sudo apt update && sudo apt upgrade -y
✅ 2. Instala dependencias necesarias
sudo apt install curl ca-certificates gnupg lsb-release -y
✅ 3. Agrega el repositorio oficial de pgAdmin
curl https://www.pgadmin.org/static/packages_pgadmin_org.pub | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/pgadmin.gpg

echo "deb https://ftp.postgresql.org/pub/pgadmin/pgadmin4/apt/$(lsb_release -cs) pgadmin4 main" | sudo tee /etc/apt/sources.list.d/pgadmin4.list
✅ 4. Instala pgAdmin (modo web)
sudo apt update
sudo apt install pgadmin4-web -y
✅ 5. Configura pgAdmin 4
Este script configurará pgAdmin, creará la cuenta de administrador y levantará el servicio.

sudo /usr/pgadmin4/bin/setup-web.sh
📌 Durante este paso:

Te pedirá correo para el usuario administrador.
Y una contraseña segura.
Correo:hernanh@salgado-law.com
pass: AdminSalgadoBd3027@+



