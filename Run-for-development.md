## Run the server

SSH into to the VM, activate the virtualenv and run the server:

```
vagrant ssh
cd /vagrant/
source env/bin/activate
python cadasta/manage.py runserver
```

## Run the client

Change into the `app` directory and start the development server:

```
cd app
npm start
```

**Note**: this is *not* inside the Vagrant VM!
