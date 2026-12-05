# Silverstripe prettyphoto module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-prettyphoto.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-prettyphoto)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-prettyphoto/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-prettyphoto/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-prettyphoto/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-prettyphoto?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/prettyphoto/version)](https://packagist.org/packages/sunnysideup/prettyphoto)
[![License](https://poser.pugx.org/sunnysideup/prettyphoto/license)](https://packagist.org/packages/sunnysideup/prettyphoto)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/prettyphoto/d/monthly)](https://packagist.org/packages/sunnysideup/prettyphoto)


## TL;DR

Adds the jQuery Pretty Photo extension to your
Silverstripe Website.

SEE:
- http://www.no-margin-for-errors.com/projects/prettyphoto-jquery-lightbox-clone/
- http://jquery-plugins.net/prettyphoto-jquery-lightbox-clone


### Developer

Nicolaas Francken [at] sunnysideup.co.nz


### Requirements

see composer.json


### Documentation

Please contact author for more details.

Any bug reports and/or feature requests will be
looked at in detail

We are also very happy to provide personalised support
for this module in exchange for a small donation.


### Installation Instructions

1. add module as per usual

2. add the following stuff to controller class:

```php
class Page_Controller extends ContentController {

    function init(){
        parent::init();
        PrettyPhoto::include_code();
    }

}
```

OR TO REMOVE IT LIKE THIS:

class MyPageWithoutPrettyPhoto_Controller extends Page_Controller {

    function init(){
        parent::init();
        PrettyPhoto::block();
    }

}


3. in your templates, add (the rel="prettPhoto" is the magic part):

 <a href="mylargepicture.gif" rel="prettyPhoto"><img src="mysmallpicture.gif" /></a>

 OR FOR A SET OF PHOTOS:

 <a href="mylargepicture.gif" rel="prettyPhoto[gallery]"><img src="mysmallpicture.gif" /></a>
 <a href="mylargepicture.gif" rel="prettyPhoto[gallery]"><img src="mysmallpicture.gif" /></a>

4. Review configs and add entries to app/_config/config.yml
(or similar) as necessary.
In the _config/ folder of this module
you can usually find some examples of config options (if any).

### Config Examples

check http://www.no-margin-for-errors.com/projects/prettyphoto-jquery-lightbox-clone/
for more details.


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/prettyphoto
```

### Configuration



In the `_config` folder you will find the `prettyphoto.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `prettyphoto.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
