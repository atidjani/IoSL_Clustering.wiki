# Visualizer #

Note: The visualizer is still in construction. It can be affected my modifications that are not reported in this guide. We will try to keep this guide as update as possible, but we are not able to do miracles, yet. Ask on Slack or use your head if something in this guide doesn't correspond to the reality.

## Install Docker ##
The easiest way to run the Visualizer is by using Docker and the tool Docker Compose. On windows docker is not working due to the many pathname errors, which are also hardcoded in docker itself.

To install docker there are instructions on the docker install page:
https://docs.docker.com/engine/installation/

another useful instruction page is: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04
to add docker to the apt resources do:

'echo "deb https://apt.dockerproject.org/repo ubuntu-xenial main" | sudo tee /etc/apt/sources.list.d/docker.list'

For Ubuntu it is important to follow the instructions on the: 
https://docs.docker.com/engine/installation/linux/ubuntulinux/
This should lead to a completely installed docker. Some of us however experienced problems with installing the docker composer, to see if docker composer is rightly installed use the command:
 `docker-compose  --version `
If the build is unkown or the build is not installed do the following on linux:

`sudo -i`

`curl -L https://github.com/docker/compose/releases/download/1.7.1/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose`

`chmod +x /usr/local/bin/docker-compose`

## Run ##

The first thing that needs to be done is the building of the containers. Place yourself in the parent directory of the project and run `docker-compose build` this command will take a while (a long one) it has to download the base images from internet, install the required software and do other stuff that will be explained later in the dedicated part. Good news is, you will run this command only once. 

The first time that the container is executed, and in general every time that you don't kill gracefully the database container, Django will detect that the database is missing. It may happen, for some obscure reasons, that the server is started before that the database is created. In this case you will see a lot of errors in the output and you will not be able to connect to the server.
To avoid this you have to options: either start the containers as written below, the web container will fail, stop docker-compose gracefully (meaning type CTRL-C and wait until docker-compose returns) and start again docker-compose. Or, type this command `docker-compose run web /bin/bash -c 'python2 Visualizer/manage.py makemigrations && python2 Visualizer/manage.py migrate'`

When the building of the containers is completed you can launch them with `docker-compose up`. This will start the database container and the container with the actual code. To determine which is the IP address of the Django container run `docker inspect [Parent Directory Name]_web_1`. In the output you will find the IPAddress. Open your favourite browser and visit the page [IPAddress]:8000. 

### Noise functions  ###

To modify the dataset and add some noise points you can use the `Noise Functions` field. The format to add one or more noise functions is `([Function _without_ y=], [x lower limit], [x upper limit], [sigma], [# Points]);(another function)`. The input string is validated with this format.  An example function could then be: (x+0.004,0.3,0.50,0.1,100).

Particular focus should be place on the function . It accepts only single parameter function and the parameter is X. There is a limited set of operator + - * / ** (exponential). There is no sqrt, to do it just use **0.5. You can use as many parenthesis as you wish, as long as you stick just with the normal ones. 
The points are chosen randomly based on the X domain and the sigma gave in input. To add the noise points to the plot, mark the field `Generate new noise`. Every time that the button `Recompute` is clicked a new set of noise point is generated. To change the other parameters without affecting the noise points generated deselect `Generate new noise`.
To remove the noise points from the plot, just delete the field `Noise Functions` and click on `Recompute`.


## Components ##

The Visualizer is build with the Django Framework. The structure of the project is:
```
App
db.sqlite3
manage.py
Visualizer
```

`manage.py`: This is the script used to run the development server, create and update the tables in the database and start the cronjobs.

`Visualizer`: This is the directory of the configuration file of the project. The interesting files are:
* `settings.py` : Here you can find all the configuration variables of the project. The apps installed, the configuration for the database, configuration for the cookies/sessions, the path of the directory for the static files (.css, .js, images, and so on), and the path for the cronjobs.
* `urls.py`: This file is responsible of matching the urls with the views to display. At this level it specifies that all the urls that are not /admin should be handled by the App.

`db.sqlite3`: I have no idea of what is it. Probably we don't need it. I will try do delete it.

`App`: In this directory there is the source code for our application.
*   `admin.py` : Nothing interesting here. 
*  `apps.py` : Here there is just the name of the app.
*  `cron.py` :  Module responsible to delete the entries older than 6h from the database. 
*  `forms.py` : Module that contains all the forms in the application. Every form has the filed that compose it and a function to check the input data. 
*  `models.py` : Module that contains the model to store the datasets in the database. The model checks that the dataset respects the standard: feature_1,feature2. The model has also to save the dataset as a file to be processed by the different scripts. The file name is computed by hashing the system time. The function returns the file name, to delete the file once the computation is finished.
* `noise.py`: This module is responsible for the parsing of the functions given in input to generate the noise and for the generation fo the noise points. To get the noise points call `Noise.generatePoints()`.
* `runners.py`:This module is responsible for the execution of the different clustering algorithms.
* `tests.py`: Pff, real programmers don't use tests.
* `urls.py` : This module manages the mapping urls to views. If you create another view, make sure to add the right url here.
* `views.py `: This module contains the different views of our apps. Passing data between one view and another (such as which is the dataset used) is done through the sessions. The view is responsible of the rendering of the html files with the data computed by the App, of the redirection to another view, and so on. 
* `templates`: In this directory you will find all the html files that compose the App. 
* `static`: In this directory you will find all the .css files for the html in the /templates directory and the images. In general static files are files that are not manipulated by Django and they should be placed in this directory. To call them from a template use ` {% load staticfiles %} ' at the beginning, and then, when you need to call a file, use {% static '[File Name]' %}.

## Miscellaneous ##

If you have any questions, drop a message on Slack. If you find a bug, drop a message on Slack with the output trace of the server and the dataset you were testing. If you need a new feature, implement it. Be careful of not breaking the master branch, checkout the branch and work there. If you can't/don't want to implement it by yourself, drop a message on Slack. In the latter case, be sure of using this sequence:
* Buy me a bottle of [this](http://www.brlo.de/wp-content/uploads/2013/01/BRLO-PaleAle.png)
* Send me a message on Slack.
