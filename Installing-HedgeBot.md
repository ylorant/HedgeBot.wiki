# Installing HedgeBot

So you've decided to install HedgeBot on your channel. That's great, but the install procedure is not the same whether you're on Windows or Linux (I haven't tried OS X, but I think that's about the same as Linux).

## Some info before installing

Here is some general info about HedgeBot that is useful to know before beginning the installation of it. This 

## Installing on Linux

### Install PHP for command line use

Before installing HedgeBot on Linux, you'll have to get **PHP** running on it. For this, you just need to install it with your favorite package manager. You'll also need to install the **PHP command line utility (PHP-CLI)** to be able to launch the bot directly from the command line.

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

### Downloading and installing HedgeBot

TBA

## Installing on Windows