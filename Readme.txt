Docker and laravel 



docker compose run app sh -c "composer create-project laravel/laravel /tmp/laravel"
It will finish Laravel install
You can then copy files to your host

docker ps -a
Get the container ID (Look for the most recent container from docker-php_app service)


docker cp abc123def456:/tmp/laravel/. ./app/
Copy files to host
Note the dot . at the end — it copies all contents of /tmp/laravel into ./app/.


docker rm abc123def456
Remove temporary container


Get-ChildItem app
Verify files on host


docker compose up -d --build
Start your stack


If permission denied occurs
cd app
docker compose exec app sh
# Change ownership to www-data
chown -R www-data:www-data /var/www/html/storage /var/www/html/bootstrap/cache 
# Make folders writable
chmod -R 775 /var/www/html/storage /var/www/html/bootstrap/cache
exit
docker compose exec app php artisan view:clear
docker compose exec app php artisan cache:clear
docker compose exec app php artisan config:clear


Key incorrect issue
Make APP_KEY= in env
docker compose exec app php artisan key:generate
docker compose exec app php artisan config:clear
docker compose exec app php artisan cache:clear
docker compose exec app php artisan route:clear
docker compose exec app php artisan view:clear





Docker Basic Commands

docker ps
docker ps -a
docker run nginx
docker run -p 8080:80 -d ngnix:latest or docker run -p 8080:80 -d ngnix:1.27.0
docker run -p 8080:80 -d ngnix@sha:jkdfh…..: (recommended for production since more secure since 1.27 now maybe 1.27.0 and in future it will be 1.27.1 or above)
docker logs <containerID>
docker stop <containerID>
docker container prune (remove all stopped containers)
docker compose up
docker compose down
docker compose -f docker-compose.dev.yaml up -d --build
docker compose -f docker-compose.dev.yaml up -d
docker compose -f docker-compose.dev.yaml up down
