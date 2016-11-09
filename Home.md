# Materials
* http://djangobook.com/

# CI
https://travis-ci.org/

# Basic commands
* Create new project 

django-admin startproject <project-name>
* Prepare and init database structure

python manage.py migrate

* Create application super user

python manage.py createsuperuser

* Start server with application

python manage.py runserver

* Application shell

python manage.py shell

* Create new application module

django-admin startapp <app-name>

* Verify project

python manage.py check

* Generate database migration content

 python manage.py makemigrations

* Generate migration SQL

python manage.py sqlmigrate <app-name> <migration-id> 

