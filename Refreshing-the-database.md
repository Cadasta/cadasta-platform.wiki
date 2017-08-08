If you want to wipe out your development database and start from scratch, follow these steps:

```
dropdb -U cadasta 'cadasta';
createdb -U cadasta 'cadasta';

./manage.py migrate
./manage.py loadpolicies
./manage.py loadstatic
./manage.py loadfixtures
```