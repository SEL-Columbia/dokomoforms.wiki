> Note: This document is a work in progress.

## Using Docker Compose for Deployment

[Docker Compose](https://docs.docker.com/compose/) allows you to manage multiple interconnected Docker containers at once. In this case, there are 3 Docker containers: one for the PostgreSQL, one for Nginx, and one for the Dokomo Forms webapp itself.

Once you have `docker-compose` installed, you just need a few configuration files to get things up and running.

# Install Docker Compose

The Docker Compose website has detailed instructions at https://docs.docker.com/compose/install/ for installing Docker Compose, which is a separate tool from the main `docker` program and service.

# Download the configuration files

Generally speaking, you should not need to edit these configuration files.

You can download them using `$ curl -LO https://some-github-url`

1. `docker-compose.yml`

  You can find this file here: https://raw.githubusercontent.com/SEL-Columbia/dokomoforms/master/docker-compose.yml

  It describes the 3 Docker images to use and how Docker Compose should set them up.

2. `nginx.conf`

  You can find this file here: https://raw.githubusercontent.com/SEL-Columbia/dokomoforms/master/nginx.conf

  It tells Nginx how to route IPv4 and IPv6 traffic on port 80 (port 443 coming soon (Let's Encrypt)) to the webapp.

# Start the application

Assuming that you have installed Docker Compose and you are in a directory containing your `docker-compose.yml` and `nginx.conf` files, all you have to do is:

```
$ docker-compose up -d
```

This command will pull the 3 Docker images, start them, and link them together.

The `-d` flag (for [detached mode](https://docs.docker.com/compose/reference/up/)) means that the containers will run in the background, so you can't accidentally close the running webapp.

If everything has gone right, you should be able to do this:

```
$ docker-compose ps
    Name                   Command               State              Ports            
------------------------------------------------------------------------------------
root_db_1       /docker-entrypoint.sh postgres   Up      5432/tcp                    
root_nginx_1    nginx -g daemon off;             Up      443/tcp, 0.0.0.0:80->80/tcp 
root_webapp_1   bash -c head -c 24 /dev/ur ...   Up      8888/tcp 
```

This shows that there are 3 running containers: the database container with port 5432 open, the Nginx container with ports 443 and 80 open (exposed as port 80 of the host machine), and the webapp container with port 8888 open.

For further reference on the `docker-compose` program, go to this page: https://docs.docker.com/compose/reference/