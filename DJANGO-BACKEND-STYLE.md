# First read here!

https://github.com/HackSoftware/Django-Styleguide#what-is-this

# How to migrate from sqlite to postgress

https://sweetcode.io/django-postgresql-migration-from-sqlite/
Just do it on local machine is ok, no need to access to server whatever
1. connect to local DB
2. python manage.py dumpdata > data.json OR python -Xutf8 ./manage.py dumpdata > data.json
3. disconnect local DB, connect to prod DB
4. python manage.py loaddata data.json
