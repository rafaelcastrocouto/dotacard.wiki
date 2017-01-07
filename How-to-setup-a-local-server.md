[1]: http://dotacard.herokuapp.com

[2]: https://github.com/rafaelcastrocouto/dotacard/fork

[3]: https://github.com/rafaelcastrocouto/dotacard/archive/gh-pages.zip

[4]: http://steamcommunity.com/sharedfiles/filedetails/?id=500624204

[5]: http://dotacard.ga

**Local install: easy 3-step setup**

If you want to setup your own local server instead of [playing online][1], just follow this steps: 

 * **![Linux](https://sites.google.com/site/rafaelcastrocouto/download/linux.png "Linux") Linux**

    1 - [Download](http://nodejs.org/download/) and install [Nodejs](http://nodejs.org/)

    2 - [Fork][2] or [download][3] this git repository

    3 - Run the following commands in a [terminal](https://help.ubuntu.com/community/UsingTheTerminal), at the repository folder you just downloaded:

    `npm install` and press **Enter** (it worked if it ends with ok)

    `HOST=localhost PORT=80 node server.js` and press **Enter** (default port: 5000)

    And it's done! If everything worked correctly you can access your [local server at http://localhost/](http://localhost/) and if you are a developer you can [debug at http://localhost/debug.html](http://localhost//debug.html) 

 * **![Windows](https://sites.google.com/site/rafaelcastrocouto/download/win.png "Windows") Windows**

    1 - [Download](http://nodejs.org/download/) and install [Nodejs](http://nodejs.org/)

    2 - [Fork][2] or [download][3] this git repository (You can use [Github for Windows](https://windows.github.com/))

    3 - Run the following commands in a [prompt](http://www.howtogeek.com/235101/10-ways-to-open-the-command-prompt-in-windows-10/), at the repository folder you just downloaded:

    `npm install` and press **Enter** (it worked if it ends with ok)

    `set HOST=localhost& set PORT=80& node server.js` and press **Enter** (default port: 5000)

    And it's done! If everything worked correctly you can access your [local server at http://localhost/](http://localhost/) and if you are a developer you can [debug at http://localhost/debug.html](http://localhost//debug.html) 