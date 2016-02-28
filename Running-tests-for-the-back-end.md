Backend tests are written and executed using [pytest](http://pytest.org/latest/) and [Django's test framework](https://docs.djangoproject.com/en/1.8/topics/testing/).

We recommend running the tests from inside your Virtual Machine using the virtualenv provided. Before running the tests, you'll need to SSH into to the Virtual Machine and activate the virtualenv:

```
vagrant ssh
cd /vagrant/
source /opt/cadasta/env/bin/activate
```

To run the tests from the repository's root:

```
py.test cadasta
```

To get coverage reports run:

```
py.test cadasta --cov=cadasta  --cov-report=html
```

This creates a HTML report under `htmlcov`. See [pytest-cov docs](http://pytest-cov.readthedocs.org/en/latest/readme.html#reporting) for other report formats.
