# DJANGO
***

## Install 
pip install Django==3.1.4  
python -m django --version  // after installation or to check if you already have it you can check with it

## Create a project
django-admin startproject mysite // mysite is name of the project

## Starting a development server
python manage.py runserver 8080 // you can use different ports by changing port number  
python manage.py runserver 0:8000 // 0 is shortcut of 0.0.0.0, you can change it in order to change server ip.  
Control+C close the server

## Startapp
python manage.py startapp appname // start an app with a given app name,  there can be more than one app in a single project.  

## Migrate
python manage.py makemigration // Use this when you make changes in models, it add that changes in migration  
pyton manage.py migrate// create database based on migrations

## heroku database settings
import dj_database_url
db_from_env = dj_database_url.config()

DATABASES['default'].update(db_from_env)

DATABASES['default']['CONN_MAX_AGE'] = 500

