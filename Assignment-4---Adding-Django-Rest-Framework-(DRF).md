# Assignment 4

## Step 0 - Create GitHub Repo and Check in
Create a git repo on github replacing **{{githubuser}}** with your github user name using the github API:

`curl -u {{githubuser}} https://api.github.com/user/repos -d '{ "name": "fooproject" }'`

When prompted, enter your github password.

Initialize the repository on your local machine:

`
git init
`

Add project files to git and make your first commit:

`
git add .
`

`
git commit -m 'first commit'
`

Add the github remote and push your project to github

`
git remote add origin https://github.com/{{githubusername}}/fooproject.git
`

`
git push origin master
`

Create a new branch for the next Assignment.  **Important Concept**. Main is always deployable.

`git checkout -b assign4`


## Step 1 -  Add DRF to the project settings
Create the file: `/fooapi/docker_settings.py` with the following contents:

```python
from django.conf import settings
import os

## connect to the linked docker postgres db
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'postgres',
        'USER': 'postgres',
        'HOST': 'db',
        'PORT': 5432,
    }
}

## we extend INSTALLED_APPS here.
## Any apps you want to install you can
## just add here (or use app.py)
settings.INSTALLED_APPS.extend([
	'rest_framework',
        'fooapi',
])

## Rest framework settings
REST_FRAMEWORK = {
    # Use Django's standard `django.contrib.auth` permissions,
    # or allow read-only access for unauthenticated users.
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.DjangoModelPermissionsOrAnonReadOnly'
    ]
}

## We set the static root to the mapped volume /code
## When you run docker-compose run web python manage.py collectstatic
## You will notice that it creates a `static` directory in the
## root folder of the project
STATIC_ROOT = '/code/static/'

```
Make sure that Django uses our `docker_settings`. Add the following at the end of the`fooapi/settings.py` file:

```python
  from todoapi.docker_settings import *
```

## Step 3 - Add the API views

Let's start an app for our API:

```
docker-compose run web python manage.py startapp api
```

We will expose Django's `User` object in our API, so add the following to your `model.py` file:

```python
from django.contrib.auth.models import User
from rest_framework import routers, serializers, viewsets

# Serializers define the API representation.
class UserSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = User
        fields = ('url', 'username', 'email', 'is_staff')

# ViewSets define the view behavior.
class UserViewSet(viewsets.ModelViewSet):
    queryset = User.objects.all()
    serializer_class = UserSerializer

# Routers provide an easy way of automatically determining the URL conf.
router = routers.DefaultRouter()
router.register(r'users', UserViewSet)
```

### Step 4 - Add our API to urls

Add our API to `fooapi/urls.py` so that we can access the API:

```python

# you'll need to add the include import
from django.conf.urls import url, include
from django.contrib import admin

# here we import the router from our views.py
# the router handles all url mapping for our app
from api.views import router

from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    url(r'^admin/', admin.site.urls),

    # This includes all our registered ViewSets
    url(r'^', include(router.urls)),

    # This provides the ability to login to the app
    url(r'^api-auth/', include('rest_framework.urls', namespace='rest_framework'))

]

## Setting up static files for development:
if settings.DEBUG == True:
  urlpatterns = urlpatterns + static(settings.STATIC_URL, document_root=settings.STATIC_ROOT)
```

### Step 5 - View the API

Start up the server to see the DRF browsable API:

```
docker-compose up
```

If you're using the docker toolkit, you will need to find the server's IP:

```
docker-machine ip default
> 1.2.3.4
```
Open in the browser: `1.2.3.4:8000`
