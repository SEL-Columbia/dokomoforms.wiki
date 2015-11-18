> Note: This document is a work in progress.

## Using Docker for Automated Deployment

`docker-machine` is the program that automates the deployment process. It can hook into many VPS providers such as [AWS](http://aws.amazon.com/), [Rackspace](http://www.rackspace.com/) and [DigitalOcean](https://www.digitalocean.com/).

Here is an example using DigitalOcean:

1. Obtain a token from DigitalOcean. Click on "Generate New Token" from the API page as indicated below.

  ![doapi](http://i.imgur.com/0SrmqX7.jpg)

2. Create a droplet with the token you have just acquired

  > $ docker-machine create -d digitalocean --digitalocean-access-token YOUR_ACCESS_TOKEN dokomoforms

3. Make your local Docker environment aware of this new machine

  > $ eval $(docker-machine env dokomoforms)

4. Run `docker-compose` with the new environment

  > $ docker-compose up -d

Now you have an instance of Dokomo Forms running on your DigitalOcean droplet!