Setup uses Ansible for both local development and deployment to AWS.  As much of the Ansible playbooks used is shared between development and production as possible, but there are inevitable differences.

## Development

Set up as described in [[Run for development]]:

Install:

- [VirtualBox](https://www.virtualbox.org/)
- [Vagrant](https://www.vagrantup.com/)
- [Ansible](http://www.ansible.com/) (version 2: install with PIP for a recent version)

Clone the [repository](https://github.com/cadasta/cadasta-platform).

Provision the VM:

```
vagrant up --provision
```

SSH into to the VM, activate the virtualenv and run the server:

```
vagrant ssh
cd /vagrant/
source env/bin/activate
python cadasta/manage.py runserver
```

The platform API server is then accessible at `http://localhost:5000/` on the host.

The client is also run inside the VM:

```
vagrant ssh
cd /vagrant/app
npm start
```

See the **Important** note below about potential pitfalls here...

## Production

Deployment onto an AWS CloudFormation stack is done using the scripts in the `deployment/scripts` directory.  Note that all of the following descriptions rely on having appropriately set-up IAM credentials on AWS.  None of this will work otherwise.  The deployment scripts are all currently configured only to work for deployments to AWS resource controlled by the main Cadasta account.  If you find yourself wanting to make mirrors of the Cadasta platform elsewhere, contact iross@cadasta.org for guidance.

### Create a new deployment

Run the `create-deployment` script, giving the name of an AWS credentials profile to use, e.g.:

```
./create-deployment cadasta
```

The credentials profile that you use needs to have permissions to create a wide range of AWS resources (CloudFormation stacks, EC2 instances, RDS instances, and supporting infrastructure).

Answer the questions asked by the script (endpoint URLs, AWS instance types) and the script will create and save a new deployment to the `cadasta-secrets` S3 bucket.

(Additionally, the `list-deployments` script will give a list of the existing deployments.)

### Deploy the platform to a fresh deployment

The `deploy` script creates a new CloudFormation stack (currently with a multi-AZ RDS database and a single EC2 instance to run the platform) and provisions it.  It is used as:

```
deploy <aws-profile> <private-key-file> <deployment-name> <deployment-version>
```

Here, `aws-profile` is the name of the AWS credentials profile to use to create the AWS resources (normally, use the same profile as for running `create-deployment`), `private-key-file` is the path to a PEM file containing the private key that will be used in the provisioning process (for Cadasta, this will usually be the `cadasta-utility.pem` file, which you can get from iross@cadasta.org if you need it), `deployment-name` is the name of a deployment created by the `create-deployment` script and `deployment-version` is a Git tag used to identify the platform version to deploy (this can be a release tag, a branch name or a commit hash).

The deployment will take some time: the initial creation of the CloudFormation stack can take around 20 minutes (most of which is taken up with setting up the RDS database instance).  Once the CloudFormation stack is live, Ansible will be used to provision the stack.

### Reprovision an existing deployment

An existing deployment with a live CloudFormation stack can be reprovisioned by the `provision` script.  This is useful for upgrades and development.  Run it as:

```
provision <aws-profile> <private-key-file> <deployment-name> <deployment-version>
```

The parameters are the same as for the `deploy` script.  The `provision` script checks for the existence of the CloudFormation stack for the deployment, then runs the full Ansible provisioning process.  (Bear in mind that this may or may not work for downgrades because of database migration issues.)

## Provisioning differences between development and production

The Ansible roles used for provisioning are listed in the following table:

| Name                  | Dev? | Prod? | Description |
|-----------------------|------|-------|-------------|
| system/aws            |      |   X   | Create `cadasta` Linux user |
| system/common         |  X   |   X   | Set up `~/.pgppass` |
| db/common             |  X   |   X   | Configure Postgres APT |
| db/development        |  X   |       | Install Postgres server and other packages; set up local authentication; create Cadasta database, database user; install PostGIS |
| db/production         |      |   X   | Install Postgres client and other packages; create Cadasta database, database user; install PostGIS |
| node                  |  X   |   X   | Set up NodeJS environment (Node 5.5.0, NPM 2) |
| cadasta/install       |      |   X   | Set up `/opt/cadasta`; clone `cadasta-platform` repo; set up environment variables |
| cadasta/application   |  X   |   X   | Create virtual environment; install requirements; Django migrate |
| cadasta/development   |  X   |       | Install Python development requirements |
| cadasta/production    |      |   X   | Build front-end Webpack bundle |
| webserver/common      |  X   |   X   | Install nginx |
| webserver/development |  X   |       | Set up development site configuration |
| webserver/production  |      |   X   | Install uWSGI; set up uWSGI emperor process; set up production site configuration; set up uWSGI |

The primary differences between development and production are:

1. In development, the initial database tasks that are performed using the `postgres` database user rely on peer authentication (i.e. they must be performed by the `postgres` *Linux* user), while in production, the `postgres` database user on the RDS instance is set up with password-based login credentials (`postgres`; `postgres`).  There's no easy way to parameterise this difference in Ansible, so these tasks are done using separate roles (`db/development` and `db/production`) for development and production.

2. In development, the web server setup is simple, since it is assumed that developers will SSH into the virtual machine and start the Django development server manually.  In production, the platform Django application is managed by uWSGI, so there is a more complicated setup required to deal with this.

3. To avoid storing secrets in public repositories, values need to be passed to production hosts in environment variables.  This isn't a problem in development, since everything is fixed and simple.  In production, things are more complicated.  In particular, values in the Django [config.settings.production](https://github.com/Cadasta/cadasta-platform/blob/master/cadasta/config/settings/production.py) settings files are all taken from environment variables.  These are needed in two places: first, for running the uWSGI instances that manage the Django app, and second, when Django database migrations are done, or when administrators need to perform actions on the production host.  In the first case, the environment variable settings are put into the `uwsgi.ini` file for the application.  The second case is managed by putting environment variable settings additionally into the global `/etc/environment` file, *and* by enabling these environment variables for use in SSH secure sessions (otherwise tasks run from Ansible won't pick up the values from `/etc/environment`).  (These two different approaches are needed because the initial launch of the uWSGI instances doesn't pick up a new shell environment.)

## Important

In order to maintain consistency between the development and production environments for the front-end code, specific version of NodeJS and NPM are installed in both instances, on the AWS instance for production and in the VM for development.  You can get into a mess when developing if the Node and NPM versions on your host system are very different from the versions used in the VM (NodeJS 5.5.0 and NPM 2).
