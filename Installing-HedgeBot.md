# Installing HedgeBot

So you've decided to install HedgeBot on your channel. That's great, but the install procedure isn't that simple, and it will require to follow some steps described below. Take your time to read that, as doing a mistake can be easily made.

## Some info before installing

Here is some general info about HedgeBot that is useful to know before beginning the installation of it. This bot is written in a programming language called **PHP** which has the particularity to be an interpreted **script language**. That means you don't get an executable program nice and ready to launch, but you get to download the bot's source code on your computer and then install an **interpreter** that understands this code to run it. 

This is a little less convenient than a nice `.exe` to launch, but this solution allows the programming to be way more easier and flexible (that means you can upgrade and extend the bot more easily than if it was a compiled program).

Also, this means that we'll have to install the PHP interpreter before installing the bot, and that's the procedure which is different whether you're on Linux or Windows (or OS X).

## Install PHP for command line use

Before installing the bot, we need to install its interpreter, the PHP interpreter (that I'll call "PHP" from now on). But the instructions on how to do that aren't the same on Linux than on Windows. So refer to the good section to find the proper way to install PHP on your system.

### Installing on Linux

Before installing HedgeBot on Linux, you'll have to get **PHP** running on it. For this, you just need to install it with your favorite package manager. You'll also need to install the **PHP command line (PHP-CLI)** to be able to launch the bot directly from the command line.

On Debian, it goes like this (the PHP runtime is installed as a dependency of PHP-CLI) :
```
apt-get install php5-cli
```

On Fedora, it looks like that (like Debian, the runtime is installed as a dependency) :
```
yum install php-cli
```

After doing that, you can test that your PHP is correctly installed by typing `php -v` in a console, it should give you something like this :
```
$ php -v
PHP 5.6.15-1 (cli) 
Copyright (c) 1997-2015 The PHP Group
Zend Engine v2.6.0, Copyright (c) 1998-2015 Zend Technologies
    with Zend OPcache v7.0.6-dev, Copyright (c) 1999-2015, by Zend Technologies
```


### Installing on Windows

TBA


## Downloading and configuring HedgeBot for first use

Now that we have installed PHP, we can go to the next step : install HedgeBot. For that, you'll need to download the current source code to your computer. To do this, go to [this link](https://github.com/ylorant/HedgeBot/archive/master.zip) (this is the link available on the "Download ZIP" button on the project's home GitHub page), or better, if you know how to use a Git client, just clone the project in whatever folder you want to.

Once it is downloaded (and if you downloaded the archive), extract the archive into a folder, and name this folder conveniently (for example, "HedgeBot", that's how i'll reference this folder from now on).

Go into the bot's folder and then go into the "conf" folder. Here you'll see a "config.ini.sample" file, copy that and rename it as "config.ini", and open it in your favorite text editor.

*Note for Windows users: If you don't have a good text editor installed and you can only open it in MS Notepad, I strongly advise you to download an alternative, more powerful text editor (even more if you want to develop your own functions into the bot). A good candidate for this is [Notepad++](https://notepad-plus-plus.org/).*