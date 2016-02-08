For development, we recommend to run server-side components inside a VirtualBox that is provisioned using Vagrant and Ansible. Client-side components should be build and run on the host system using the provided Webpack configurations. 

1. To get started install the prerequsites on your host machine:

	- [VirtualBox](https://www.virtualbox.org/)
	- [Vagrant](https://www.vagrantup.com/)
	- [Ansible](http://www.ansible.com/) (version 2 or later)

2. Clone the [repository](https://github.com/cadasta/cadasta-platform) from Github.

3. Provision the VM (this may take a while):
	```
  vagrant up --provision
  ```
The provisioning provides everything that is required for server-side components and most of the requirements for front-end development. 

To build and run client-side components you will also need to install Node and SASS on your host machine:

- [NodeJS](https://nodejs.org/) (v4.x+ required, with NPM 2)
- [SASS](http://sass-lang.com/install) (you might have to install [Ruby](https://www.ruby-lang.org/en/documentation/installation/) as well)