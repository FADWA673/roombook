# RoomBook
API de consultation des salles avec Flask, PostgreSQL, Redis et Nginx.
## Demarrage
1. Copier .env.example vers .env.
2. Renseigner les variables dans .env.
3. Executer docker compose up -d.
## API
http://localhost:8000/salles
## Administration
docker compose --profile outils up -d
## Arret
docker compose down
