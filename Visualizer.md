# Visualizer #

The visualizer is a tool build to execute and visualize the results of the executions of the different algorithms used in this project. The tool allows to easily execute the algorithms with different parameters and to add noise points in the datasets. An overview of the tool and its components is offered on this page, more detailed comments can be found in the source code itself.

##  Docker ##
The visualizer is build using Docker and Docker compose. In particular the system is composed by two containers, one called `db` running an image of PostgresSQL that is used to store the datasets uploaded by the users, and the second one to run all the code called `web`. On the web container a JVM  is running to execute the Elki code, a R interpreter to execute the R implementation of OPTICS and a Python2 interpreter to run the visualizer itself and the code for the Python implementation.

### Install Docker ###
If you are using a Linux distribution there should be a Docker package in the standard repository.  For Ubuntu run the following commands: 

```echo "deb https://apt.dockerproject.org/repo ubuntu-xenial main" | sudo tee /etc/apt/sources.list.d/docker.list ```

This should lead to a completely installed docker. Some of us however experienced problems with installing the docker composer, to see if docker composer is rightly installed use the command:

```docker-compose  --version ```
If the build is unkown or the build is not installed do the following:

```sudo -i```

```curl -L https://github.com/docker/compose/releases/download/1.7.1/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose```

```chmod +x /usr/local/bin/docker-compose```

There is a Docker version also with Windows, but it is still under development and causes a lot of troubles for this project.

## Run ##

The first thing that needs to be done is the building of the containers. Place yourself in the parent directory of the project and run `docker-compose build` this command will take a while (a long one) it has to download the base images from internet, install the required software and do other stuff that will be explained later in the dedicated part. Good news is, you will run this command only once. 

The first time that the container is executed, and in general every time that you don't kill gracefully the database container, Django will detect that the database is missing. It may happen, that the server is started before that the database is created. In this case you will see a lot of errors on the console and you will not be able to connect to the server.
To avoid this you have to options: either start the containers as written below, the web container will fail, stop docker-compose gracefully (meaning type CTRL-C and wait until docker-compose returns) and then start again docker-compose. Or, type this command: `docker-compose run web /bin/bash -c 'python2 Visualizer/manage.py makemigrations && python2 Visualizer/manage.py migrate'`

When the building of the containers is completed you can launch them with `docker-compose up`. This will start the database container, the web container and it will link them in a way that they are able to communicate. To determine which is the IP address of the Django container run `docker inspect [Parent Directory Name]_web_1`. In the output you will find the IPAddress. Open your favourite browser and visit the page [IPAddress]:8000. 

## Noise functions  ##

The visualizer gives the opportunity of modify the datasets by adding other points. The points are generated randomly based on the function(s) given in input.
Every result page has a  `Noise Functions` field to do so. The format to add one or more noise functions is `([Function _without_ y=], [x lower limit], [x upper limit], [sigma], [# Points]);(another function);...`. The input string is validated with this format.  An example function could then be: (x+0.004,0.3,0.50,0.1,100).
The x value of each point is chosen randomly (with uniform distribution) among all the points between _x lower limit_ and _x upper limit_. To choose the y value, the system evaluates the function on the point x, and will chose randomly (with normal distribution mean: f(x) and sigma the sigma given in input) a value for y.

Particular focus should be place on the function . It accepts only single parameter function and the parameter is x. There is a limited set of operator + - * / ** (exponential). There is no sqrt, to do it just use **0.5. You can use as many parenthesis as you wish, as long as you stick just with the normal ones (). 
To add the noise points to the plot, mark the field `Generate new noise`. Everytime that the button `Recompute` is clicked a new set of noise point is generated. To change the other parameters without generating new noise points deselect `Generate new noise`.
To remove the noise points from the plot, just delete the field `Noise Functions` and click on `Recompute`.

## Components ##

The Visualizer is build with the Django Framework. The structure of the project is:
```
App
db.sqlite3
manage.py
Visualizer
```

`manage.py`: This is the script used to run the development server and to create and update the tables in the database.

`Visualizer`: This is the directory of the configuration files of the project. The interesting files are:
* `settings.py` : Here you can find all the configuration variables of the project. The apps installed, the configuration for the database, configuration for the cookies/sessions and the path of the directory for the static files (.css, .js, images, and so on)
* `urls.py`: This file is responsible of matching the urls with the views to display. At this level it specifies that all the urls that are not /admin should be handled by the App.

`App`: In this directory there is the source code for our application.
*   `admin.py` : Nothing interesting here. 
*  `apps.py` : Here there is just the name of the app.
*  `forms.py` : Module that contains all the forms in the application. 
*  `models.py` : Module that contains the model to store the datasets in the database. A dataset entry is composed by `key, creationTime, data ( the dataset points), noise (the noise points)`. The model checks that the dataset respects the standard: feature_1,feature2. All the implementations of the algorithms (except for the Python one) reads the input as source file. For this reason, the model contains a function `writeFile` to get the data from the database and write it to a file. The file name is computed by hashing the system time and the functions returns it. In this way the viewer responsible of calling the execution of the algorithm can delete the file once the computation is over. 
To keep the database clean, the systems checks, at every page request, for entries that are older than 6 hours (creationTime). All the old entries are deleted.
* `noise.py`: This module is responsible for the parsing of the functions given in input to generate the noise and for the generation fo the noise points. To get the noise points call `Noise.generatePoints()`.
* `runners.py`:This module is responsible for the execution of the different clustering algorithms. It uses the Python _subprocess_ library to start a new thread and call the different implementations in the different languages. The output  of the call is then collected and parsed to get the number of clusters identified by the algorithm, the reachability plot in case of OPTICS and on which cluster every point has been assigned to.
* `tests.py`: 
* `urls.py` : This module manages the mapping of the urls to views. 
* `views.py `: This module contains the different views of our apps. Passing data between one view and another (such as the key of the dataset used) is done through a sessions. The view is responsible of the rendering of the html files with the dynamic part of the page: the points and the reachability distances of the algorithm execution, the form to change the parameters, and a list of the points on which the algorithm has been run. The list can then be copied and used for future tests. 
* `templates`: In this directory you will find all the html files that compose the App. Of particular interest are the `ResultTemplate{OPTICS, STSC}.html` that are responsible of plotting the results given by the view. To do so they use the Javascript library D3.js. 
* `static`: In this directory  can be found all the .css files for the html in the /templates directory and the images. In general static files are files that are not manipulated by Django and they should be placed in this directory. To call them from a template use ` {% load staticfiles %} ' at the beginning of the file, and then, when you need to call a file, use {% static '[File Name]' %}.

## Demo ##

A short video demo of the visualizer tool is available here: https://www.youtube.com/watch?v=wKfX6T4Gl7Y

## Others ##

Sper
