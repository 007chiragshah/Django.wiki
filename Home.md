Welcome to the Django wiki!

# Install Django:

-  To install the Django you should have Python installed
-  python version should be more than 3.6 and the pip version should be more than 19.0
-  Now run the below commands to install Django
-  If we install Django directly then it will be available for the entire machine but what if you want to have different configurations for 
   Django for different projects
-  for that, we need to install the virtual environment by the below command
  
   1. pip install virtualenvwrapper-win    #to install virtual environment
   2. python -m venv myworld               #to create the virtual environment and in that Test is the name of the virtual environment it 
                                            will be anything you want
   3. source Test/bin/activate             #To activate the virtual environment
  
-  Once you activate the virtual environment now need to install the Django by using the below commands
      
   1. pip install Django            #to install the Django
   2. django-admin --version        #to check the Django version and verify that Django is installed or not

***

## Creation of first project

- Now we will create our first project
- Create the directory for that environment for the first project as Project.
  1. mkdir project                         #to create a directory
  2. cd project                            #to reach that project
  3. django-admin startproject cimcon      #to create any project

- Now once the project is created you can check there folder is created with the name of the project, go into that folder
- There you will find the folder with the project name and one file 'manage.py'.
- and in folder you will below 4 files -
  1. urls.py - it used to handle the URLs
  2. wsgi.py - deploy the project on the prod server
  3. we are not using other files

- Django gives a server while we installed it which is managed by the manage.py
- To access the server we need to run the below command
  1. python manage.py runserver

- After running this we can see our server is up and running and URL is http://127.0.0.1:8000/


***

## First App in Django

- There are 2 types of web applications: 1. Static Pages and 2. Dynamic Pages
- 1. Static Pages - It means that everyone can see the same page.
- 2. Dynamic Pages - It means that pages are different for everyone For ex- Facebook, Bank accounts.


