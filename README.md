
## REFERENCES

- [Official Docs](https://docs.djangoproject.com/en/6.0/)
- [W3Schools](https://www.w3schools.com/django/index.php)





## SET UP VIRTUAL ENVIRONMENT

### 1. Create

    ```bash
        sudo apt install python3-full python3-venv python3-pip
        cd /path/to/root/directory/of/virtual/environment
        python3 -m venv <venv> --clear
    ```

### 2. Activate (every time I work on project)

    ```bash
        cd /path/to/root/directory/of/virtual/environment
        source venv/bin/activate
    ```

### 3. Deactivate

    ```bash
        deactivate
    ```





## INSTALL DJANGO

    ```bash
        python -m pip install --upgrade pip
        pip install django
    ```





## REQUIREMENTS

    ```bash
        pip list                        # Check installed packages
        pip freeze > requirements.txt   # Save requirements (to share with teammates)
        pip install -r requirements.txt # Install from requirements (onboarding)
    ```





## CREATE NEW PROJECT 
<!-- Entire website -->

    ```bash
        cd /path/to/root/directory/of/virtual/environment
        django-admin startproject <project-name>
    ```





## CREATE NEW APP
<!-- Separte pages, like home, auth, feed, etc. -->

    ```bash
        cd <project>                            # Not <project>/<project>
        python manage.py startapp <app-name>
        python manage.py migrate
        python manage.py createsuperuser
    ```





## ROUTING

### 1. CREATE /<project>/<app>/templates/<template>.html

### 2. UPDATE /<project>/<app>/views.py

    ```python
        from django.shortcuts import render
        from django.http import HttpResponse                    # Add this
        from django.template import loader                      # Add this

        def <controller>(request):                              # Create this controller
            template = loader.get_template('<template>.html')
            return HttpResponse(template.render())
    ```

### 3. CREATE /<project>/<app>/urls.py

    ```python
        from django.urls import path
        from . import views

        urlpatterns = [
            ...
            path('<route>/', views.<controller>, name='<app>')  # Add this route
            ...
        ]
    ```

### 4. UPDATE /<project>/<project>/urls.py

    ```python
        from django.contrib import admin
        from django.urls import path, include                   # Add 'include'

        urlpatterns = [
            ...
            path('<route>/', include('<app>.urls')),            # Add this route
            ...
        ]
    ```

### 5. UPDATE /<project>/<project>/settings.py

    ```python
        INSTALLED_APPS = [
            ...
            '<app>',                                            # Add app
            ...
        ]
    ```





## UPDATE MODEL

    ```bash
        cd <project>
        python manage.py makemigrations <app>
    ```





## RUN DEVELOPMENT SERVER

    ```bash
        cd <project>
        python manage.py runserver
    ```