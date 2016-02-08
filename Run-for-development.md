## Run the server

After [installing the platform](https://github.com/Cadasta/cadasta-platform/wiki/Installation) into a Vagrant VM, you can run the server-side components from that VM.

1. To run the server, SSH into the VM:

	```
	vagrant ssh
	```

2. Inside the VM change to the directory `/vagrant`. This is a shared directory that is synchronized with your host system.

	```
	cd /vagrant/
	```

3. All requirements are installed in a [virtual environment](https://virtualenv.readthedocs.org/en/latest/) under `/vagrant/env`. To make use of the installed requirements, activate the virtual environment. 

	```
	source env/bin/activate
	```

4. Finally run the Django development server. 

	```
	python cadasta/manage.py runserver
	```

	The Cadasta API is then available under `http://localhost:5000/` from the host system.

## Run the client

The client should be run from the host system and *not from inside the VM*. To run both client and server next to each other, you’ll need each in a separate terminal window. 

Client-side components live inside directory `app`. To run the client, change into `app`, install the Javascript dependencies, and run the development server. 

```
cd app
npm install
npm start
```

`npm start` is a shortcut to a [Webpack](https://webpack.github.io/) command, which compiles the ES2015 sources into ES3 and starts the development server. The client is available from your host system at `http://localhost:8080`.

**Note** You almost certainly need to be running NPM 2, *not* NPM 3!