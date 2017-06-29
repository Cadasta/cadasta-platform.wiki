## Run the server

After [installing the platform](https://github.com/Cadasta/cadasta-platform/wiki/Installation) into a Vagrant VM, you can run the Django server from that VM.

1. To run the server, SSH into the VM:

   ```
   vagrant ssh
   ```

2. Inside the VM change to the directory `/vagrant/cadasta`. This is a shared directory that is synchronized with your host system.

   ```
   cd /vagrant/cadasta
   ```

3. All requirements are installed in a [virtual environment](https://virtualenv.readthedocs.org/en/latest/) under `/opt/cadasta/env`. This virtual environment is automatically activated when you SSH into the VM.

4. Run the Django development server.

   ```
   cd cadasta
   ./runserver
   ```

   The Cadasta platform is then available at `http://localhost:8000/` on the host system.

## VM structure

The following diagram shows the processes set up within the development VM and the correspondence between network ports on the VM and host (assuming that you've followed the instructions above and have started the development Django server):

![Development VM setup](dev-setup.png)

 * The Django development server runs on port 8000 and talks to the development database, set up as a Postgres instance within the VM.
 * The Django development server port 8000 is exposed as port 8000 on the host machine.
