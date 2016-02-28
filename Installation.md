### Development setup

For development, we recommend running both server- and client-side components within a virtual machine provisioned using Vagrant and Ansible.  Client-side components are run within the virtual machine using the provided Webpack configurations.

1. To get started install the prerequsites on your host machine:

  - [VirtualBox](https://www.virtualbox.org/)
  - [Vagrant](https://www.vagrantup.com/)
  - [Ansible](http://www.ansible.com/) (version 2 or later)

2. Clone the [repository](https://github.com/cadasta/cadasta-platform) from GitHub.

3. Provision the VM (this may take a while):
   ```
  vagrant up --provision
   ```
The provisioning provides everything required for both server- and client-side components.

### Running the development servers

To run the REST API server, SSH into the virtual machine, activate the Python virtual environment and start the Django development server:

```
vagrant ssh
cd /vagrant
source /opt/cadasta/env/bin/activate
python cadasta/manage.py runserver
```

To run the development server for the client-side components, SSH into the virtual machine and use the NPM task runner to run the Webpack development server:

```
vagrant ssh
cd /vagrant/app
npm start
```

Once the Webpack development server reports that its Javascript bundle is ready (this takes a few seconds when the server is started), the Cadasta platform front page will be accessible on the host machine at `http://localhost:8080/`.
