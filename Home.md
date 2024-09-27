Building the docker image:

```bash
docker build -f Dockerfile -t insecureapps/dvwa-unauth:latest .
docker build -f Dockerfile.auth -t insecureapps/dvwa-auth:latest .
docker build -f Dockerfile.mysql -t insecureapps/dvwa-mysql:latest .

docker push insecureapps/dvwa-unauth:latest
docker push insecureapps/dvwa-auth:latest 
docker push insecureapps/dvwa-mysql:latest 
```

Then you can launch from docker compose like this:

```yaml
volumes:
  dvwa:


networks:
  nv-zap:
    external: true


services:
  dvwa:
    container_name: dvwa
    image: insecureapps/dvwa-unauth:latest
    environment:
      - DB_SERVER=db
    depends_on:
      - db
    ports:
      - "80:80"
    restart: always

  db:
    image: docker.io/library/mariadb:10
    environment:
      - MYSQL_ROOT_PASSWORD=dvwa
      - MYSQL_DATABASE=dvwa
      - MYSQL_USER=dvwa
      - MYSQL_PASSWORD=p@ssw0rd
    volumes:
      - dvwa:/var/lib/mysql
    restart: unless-stopped
```