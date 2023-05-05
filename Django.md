Welcome to the Django wiki!

# Install Django:

-  To install the Django you should have Python installed
-  python version should be more than 3.6 and the pip version should be more than 19.0
-  Now run the below commands to install Django
-  If we install Django directly then it will be available for the entire machine but what if you want to have different configurations for 
   Django for different projects
-  for that, we need to install the virtual environment by the below command
  
  //Commands.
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

- Now open any ide and go to the environment

- Now run the below command to start the app
  1. python manage.py startapp calc      #here manage.py is already available once you create the project and calc is our app name.

- create file url.py in calc and do below coding 
  1. from django.urls import path   #importing the path
  2. from . import views

     urlpatterns = [                         #here we are creating URL pattern
      path('',views.home, name='Home')]      #here we can mention empty '' or '/home' is the same
                                             #now as we are getting error as we need to create home function in calcs view.py
- Under Calc >> view.py do below coding 
  1. from django.http import HttpResponse
  2. from django.shortcuts import render

 //Create your views here.

     def home(request):                     #here we are getting the in-request form so we need to send data in response form as below
        return HttpResponse("Hello World!");

- Now once all this is done we will run the server but still, we are getting the same homepage
- It is because we also need to mention the URL in our project cimcon urls.py as below

  path('',include('calc.urls')),   #also need to import include with path as from django.urls import path, include

- Once it done, run the server and will get the hello world as output

- So what it is doing is when we run the server 
  - it goes into cimcon/urls.py and checks what home urls is
  - So in that we have mentioned that when you got the request for home go to calc.urls path
  - now in calc/urls.py we have called the function home from calc/views.py
  - In calc/view.py we have created a function called home that when get any /home request from the client returns the hello world.


***
## DTL (Django Templat Language)

- This is used when we need the page to be static but data should be dynamic.
- so now create a separate folder inside cimcon and create all the template files over there.
- We then need to give the path of the template into cimcon/setting.py >> Template >> DIRs = [os.path.join(BASE_DIR, 'Template')].
- then need to do changes in calc/view.py as we need to use render as "return render(request, 'home.html')"
- now write the html code in html file and run the server

- Now what if we want to make it dynamic
- For that go into the view file and there we can create the code as below
  return render(request, 'home.html',{'name':'chirag'})
- then we need to pass this name in html file as below -
  <h1>hello {{name}}</h1>     #here double curly brackets are used for dynamic or called ginger pattern.



- 
