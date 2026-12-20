# multienv-deployment-Girish

Deployed the multi env ticket app (react frontend + flask dev and prod backends) on AWS EC2 using docker compose.

## EC2
- t2.medium, ubuntu 22.04, us-east-1, IP 18.205.246.184
- Security group multienv-sg: 22 (ssh), 3000, 3001, 3002

## Steps
    curl -fsSL https://get.docker.com | sudo sh
    git clone https://github.com/girishchandra219/multienv-deployment-Girish.git
    cd multienv-deployment-Girish
    echo "HOST_IP=18.205.246.184" > .env
    docker compose up -d --build

## URLs
- Frontend - http://18.205.246.184:3000
- Dev - http://18.205.246.184:3000/dev
- Prod - http://18.205.246.184:3000/prod

## Containers
frontend (3000), backend-dev (3001), backend-prod (3002), mongodb. All in multienv-net network. Dev and prod use separate mongo databases.

## Testing
docker ps, curl on all ports, docker compose logs, checked frontend container can reach both backends. Screenshots uploaded in repo.

## Problems faced
- Frontend build eslint error - added DISABLE_ESLINT_PLUGIN=true in Dockerfile
- Backend url was hardcoded as localhost in Tickets.js - changed to env variables
- Backend needs mongodb - added mongo container
- Office VPN blocks 3001/3002 - tested with curl from EC2 and phone

## Notes
- Ports open to all only for this assessment
