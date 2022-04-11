# Welcome to the revent-api wiki!

This wiki will help you start your own python project with some specific tools.

Tools we are gonna use:

- [Pyenv](https://github.com/pyenv/pyenv) - To manage and set your python version

- [Poetry](https://python-poetry.org/docs/#installation) - To manage packages, dependency management

- [Direnv](https://direnv.net/docs/installation.html) - To manage our virtual environment automatically

- [Docker](https://docs.docker.com/get-docker/) - To create an image of your local setup and be able to run this anywhere

In order to be more practical, the individual installation of each tool and integration with the environment will have to be done by you via the links above.

Now that we have all the tools installed, let's follow the steps:

  1. Create your repository

  2. Clone the repository to your local workplace (we should have a .gitignore file and a README.md file)

  3. Install your python version using the terminal:

      ```bash
      pyenv install <version>
      ```

  4. Move to the project folder and create your first file (that dictates which version of python to use) by running:

      ```bash
      pyenv local <version>
      ```

  We have a new file now (.python-version) that will tell the version needed to run the app.

  5. Now we need to setup poetry so we can install packages, run:

      ```bash
      poetry init
      ```

  We can just *press Enter all the way* and configure things later.  
  Now we have a new file(pyproject.toml) which will tell us what the app's dependencies are (for now just python).

  6. Poetry also has a great feature, he creates a new virtual environment (if you don't have one) that we are gonna ignore for now:  
    Start by installing the current dependencies:

      ```bash
      poetry install
      ```

  Your current project now has a new file called poetry.lock with the installed dependencies and respective versions.

  But we don't wanna have to activate this virtual environment everytime we come to work in the project, instead we are gonna use direnv!

  7. Since you already have direnv installed and hooked into your shell, start by creating a .envrc file with the following:

  `layout pyenv <version>`

  Just change the "version" to your python version. Everytime you change .envrc file you will have to allow this change:

  `direnv allow`

  Through the terminal, leave the project folder and come back in to see your new virtual environment.

  8. To set your interpreter to use this new path, run:

        ```bash
        poetry env info --path
        ```

 Copy this path, add in the end of it /bin/python and if your are using vscode, go to settings and search for python interpreter.
 Now select to use a specific path and use the one you just copy. Press Enter and you'r done! Now vscode will use this one.

  9. Add .envrc and .direnv to your .gitignore file

  10.  Install the packages:

        ```bash
        poetry add Django
        ```

        ```bash
        poetry add strawberry-graphql
        ```

        ```bash
        poetry add isort
        ```

        ```bash
        poetry add django-environ
        ```

And so on... notice that the last package we installed is one that will allow us to use .env files to hide our secrets!

  11. Create the django app:

      ```bash
      django-admin startproject <name_of_project> .
      ```

You shuld now have a folder with the name you choosed and a manage.py at the same level of other configuration files we created so far.

  12. Create your .env file and place your SECRET_KEY from project settings in there using [django-environ](https://django-environ.readthedocs.io/en/latest/)

      - On settings.py:

        - `import environ`

        - `import os`

        - `env = environ.Env()`

        - `BASE_DIR = Path(__file__).resolve().parent.parent`

        - `environ.Env.read_env(os.path.join(BASE_DIR, '.env'))`

        - SECRET_KEY should now look like this: `SECRET_KEY = env('SECRET_KEY')`

      - On your .env file you just save the same you had on settings:

        - Example: `SECRET_KEY='django-insecure-+*(rklewjnr(klwnr0a70=ju^z)6$nujmo213po12341'`

      - add .env to your .gitignore file

  13. Start your django app Startapp

      - python manage.py startapp <name_of_app>

  14. Create a view on your app that looks like this:

      - The import: `from django.http import HttpResponse`

      - The method: `def hello(request):`

      - The return on the method:  `return HttpResponse("Hello Runtime")`

  15. On your project folder, go to urls.py and add this:

        - First the import: `from <appname> import views`

        - On urlpatterns add: `path('', views.hello, name='hello')`

  16. Now we can run the app and see a "Hello Runtime" already!

        - On settings.py add `'*'` to your allowed hosts.

        - Run: `python manage.py runserver`

        - Go to your browser and check the link provided by the command above.

  17. Create a file called Makefile and add this command plus future commands there. Check example [here](https://makefiletutorial.com/).

  18. Docker
