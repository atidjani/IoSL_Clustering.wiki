# Visualizer #

Note: The visualizer is still in construction. It can be affected my modifications that are not reported in this guide. We will try to keep this guide as update as possible, but we are not able to do miracles, yet. Ask on Slack or use your head if something in this guide doesn't correspond to the reality.

## Run ##

The easiest way to run the Visualizer is by using Docker and the tool Docker Compose. I have no idea how to run Docker and Docker Compose on Windows, but Google probably knows. 

The first thing that needs to be done is the building of the containers. Place yourself in the parent directory of the project and run `docker-compose build` this command will take a while (a long one) it has to download the base images from internet, install the required software and do other stuff that will be explained later in the dedicated part. Good news is, you will run this command only once. 

When the building of the containers is completed you can launch them with `docker-compose up`. This will start the database container and the container with the actual code. More details later. To determine which is the IP address of the Django container run `docker inspect iosl_web_1`. In the output you will find the IPAddress. Open your favourite browser and visit the page [IPAddress]:8000. Have fun!

### Noise functions format ###
##### Feature still in development #####
To add noise to the dataset fill out the field `Noise Functions`. The format for a noise function is (function, [x lower limit], [x upper limit])


## Build ##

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



## Miscellaneous ##

If you have any questions, drop a message on Slack. If you find a bug, drop a message on Slack with the output trace of the server and the dataset you were testing. If you need a new feature, implement it. Be careful of not breaking the master branch, checkout the branch and work there. If you can't/don't want to implement it by yourself, drop a message on Slack. In the latter case, be sure of using this sequence:
* Buy me a bottle of [this](http://www.brlo.de/wp-content/uploads/2013/01/BRLO-PaleAle.png)
* Send me a message on Slack.
