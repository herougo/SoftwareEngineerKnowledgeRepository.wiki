Notes:

- **App**: An app is a web application that has a specific meaning in your project, like a home page, a contact form, or a members database.
- **Views**: Django views are Python functions that takes http requests and returns http response, like HTML documents.
Views are usually put in a file called views.py located on your app's folder.

```
django-admin startproject my_tennis_club  # create project
python manage.py migrate  # apply model migrations
py manage.py makemigrations members  # create migrations based on python code changes
python manage.py runserver  # run the project
python manage.py startapp members  # create members app
```

File Structure (React App)

```
my_tennis_club
    manage.py
    members/
        migrations/
            __init__.py
        __init__.py
        admin.py
        apps.py
        models.py
        tests.py
        urls.py  # created by user
        views.py
    frontend
        src/  # created by user, contains javascript
        templates/ # created by user, contains index.html
        static  # created by user, contains css
        ...
    my_tennis_club/
        __init__.py
        asgi.py
        settings.py
        urls.py
        wsgi.py
```

my_tennis_club/members/urls.py:

```python
from django.urls import path
from . import views

urlpatterns = [
    path('members/', views.members, name='members'),
]
```

my_tennis_club/my_tennis_club/urls.py:

```python
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path('', include('members.urls')),
    path('admin/', admin.site.urls),
]
```

my_tennis_club/members/templates/myfirst.html:

...

my_tennis_club/members/views.py:

```python
from django.http import HttpResponse
from django.template import loader

def members(request):
  template = loader.get_template('myfirst.html')
  return HttpResponse(template.render())
```

my_tennis_club/my_tennis_club/settings.py:

```python
INSTALLED_APPS = [
    ...
    'members'
]
```