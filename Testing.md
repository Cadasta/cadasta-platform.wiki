## Testing the server

SSH into to the VM, activate the virtualenv:

```
vagrant ssh
cd /vagrant/
source env/bin/activate
```

From the repository's root run:

```
py.test cadasta
```

To get coverage reports run:

```
py.test cadasta --cov=cadasta  --cov-report=html
```

This creates a HTML report under `htmlcov`. See [pytest-cov docs](http://pytest-cov.readthedocs.org/en/latest/readme.html#reporting) for other report formats.

## Testing the client

From the repository's root, change into the `app` directory and run the tests:

```
cd app
npm test
```
