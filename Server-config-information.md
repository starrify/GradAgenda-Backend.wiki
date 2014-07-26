# Server

* address: lightxu.com
* User: agenda
* Password: backend_2014

**How to connect to server?**: `ssh agenda@lightxu.com`

# Mysql database

* User: agenda
* Password: backend_2014
* Database name: agenda

**How to connect to database?**: `mysql -u agenda -p`

**Use the database**: `use agenda;`

# Installation progress

reference: https://docs.djangoproject.com/en/dev/topics/install/

* mod_wsgi
  * installed in `/usr/lib/apache2/modules/mod_wsgi.so`
  * in /etc/apache2/apache2.conf `LoadModule wsgi_module /usr/lib/apache2/modules/mod_wsgi.so`
* django
  * django is installed using `pip install Django`
  * rest_framework(http://www.django-rest-framework.org/) is installed using `pip install djangorestframework`
  * MySQLdb(http://mysql-python.sourceforge.net/) is installed using `sudo apt-get install python-mysqldb`
* database config
  * Attemp to run `python manage.py syncdb"
  * Error:
`
File "/home/agenda/GradAgenda-Backend/code/backend/univinfo/models.py", line 8, in University
  semester = models.ManyToManyField(Semester)
NameError: name 'Semester' is not defined
`
* server config
  * TODO: @lightxu