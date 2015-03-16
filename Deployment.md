# Deployment via Capistrano

Automated deployments are accomplished using [Capistrano 3](http://capistranorb.com/), a reasonably simple and flexible task runner written in Ruby.

## Installing Capistrano
In order to deploy using Capistrano, you'll need to install the necessary ruby gems. We assume you have Ruby 2.* and [Ruby Gems](https://rubygems.org/) installed on your local machine. Depending on your permissions, you may need to sudo the gem installs:

```
$ gem install capistrano
```

Now you should have Capistrano available.

## Configuring for Deployment
You'll need to have access for the box to which you'll be deploying. Access is granted via SSH, so in order to deploy the application your public key needs to be added to the list of authorized keys for the deployment user.

## General Structure
Capistrano stores deployment-related files in the `config` dir in the root of the project. It breaks up deployment definitions into a main task file, `deploy.rb`, and individual configuration files for each environment. In the repo in `config/deploy` you'll find an example environment file called `staging.rb.example` -- you can update the `user`, `server`, `deploy_to`, and `branch` settings to match your server configuration, and change the filename to `[environment].rb`. You can define as many environments as you want, each specified by its own configuration file. 

## Usage
You can run Capistrano tasks at the command line in the following format:

```
$ cap [environment] [task]
```

The [environment] argument above must match the filename (minus the .rb extension) of one of your environment config files. 

Once the code base you wish to deploy is committed and tested, you can deploy to the desired environment using the `deploy` task:

```
$ cap staging deploy
```

If you wish to deploy from a specific branch, you should specify the branch name as an environment variable:

```
$ BRANCH=some-branch cap staging deploy
```

## Starting and Stopping the server
Whenever code is deployed, the server will automatically be restarted. You can manually start, stop, or restart the server from using the provided Capistrano tasks:

```
$ cap staging app:start

$ cap staging app:stop

$ cap staging app:restart
```