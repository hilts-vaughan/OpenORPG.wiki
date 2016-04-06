# Dependencies

Make sure you have all of the following installed before proceeding, you will need them to run the source code. Note: While Visual Studio is not explicitly needed to compile some things, it is the only **supported** IDE by the team.

* [Visual Studio 2013](http://www.microsoft.com/en-ca/download/details.aspx?id=40787) or [Visual Studio 2015](https://www.visualstudio.com/en-us/downloads/visual-studio-2015-downloads-vs.aspx)
* [Visual Studio Web Essentials 2013](http://visualstudiogallery.msdn.microsoft.com/56633663-6799-41d7-9df7-0f2a504ca361) or [Visual Studio Web Essentials 2015](https://visualstudiogallery.msdn.microsoft.com/ee6e6d8c-c837-41fb-886a-6b50ae2d06a2)
* [TypeScript](http://www.typescriptlang.org/)

# Setting Up

Checkout the latest version of the code you want to use. If you are interested in running this for creating a game, checkout **master** or the latest release. If you are interested in developing code, checkout **development**. Master is considered the 'stable branch'. Nothing should be broken there, theoretically.

## Dependencies
Running the server now requires a MySQL or MariaDB server instance running. To configure the connection open the App.config file in the OpenORPG.Server project, and change the connectionString attribute in the connectionStrings section accordingly with the appropriate information.
* server: the server address, '127.0.0.1' if the database is running on the same machine
* port: by default 3306
* database: default is 'orpg', likely no need to change this
* user: the database username, by default 'root'
* password: by default this is blank

## Running the game

If you want to just run the client and server to check out the sample game, do the following:

* Right click Solution "OpenORPG" in the Solution Explorer.
* Left click Properties at the bottom of the list.
* Fill out the startup projects to match that of the image below

![](http://i.imgur.com/aMGNZ14.png)

* Then right click the solution again, and click "Build Solution".


Setup the configuration for the OpenORPG.TypeScriptClient project.

* Right click on the OpenORPG.TypeScriptClient project.
* Left click Properties at the bottom of the list.
* Make sure that the Web tab is selected, and the content in it matches the image below.