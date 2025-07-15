Comandos
1- curl -fsSL https://get.docker.com | sudo bash
2- sudo usermod -aG docker $USER

Cerrar sesión y volver a entrar para que los permisos surtan efecto:

exit
ssh devadmin@IP_DE_TU_VPS
Ahora instala Docker Compose:

sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" \
 -o /usr/local/bin/docker-compose

sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version

🗂 5. Organiza carpetas base
mkdir -p ~/apps/{n8n,backend,frontend,postgres,nginx}
Esto deja listo el entorno base.

📦 6. Prueba Docker con un contenedor simple
docker run hello-world
Debe decirte que Docker está funcionando correctamente.

