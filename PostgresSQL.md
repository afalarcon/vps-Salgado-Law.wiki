YAML

version: '3.9'

services:
  postgres:
    image: postgres:16
    container_name: postgres_main
    restart: always
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: app_userSalgado
      POSTGRES_PASSWORD: SalgadoPost3027@+
      POSTGRES_DB: app_db
    volumes:
      - pg_data:/var/lib/postgresql/data

volumes:
  pg_data: