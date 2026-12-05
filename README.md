# Silverstripe perfect cms images upload module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-perfect-cms-images-uploader.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-perfect-cms-images-uploader)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-perfect-cms-images-uploader/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-perfect-cms-images-uploader/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-perfect-cms-images-uploader/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-perfect-cms-images-uploader?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/perfect-cms-images-uploader/version)](https://packagist.org/packages/sunnysideup/perfect-cms-images-uploader)
[![License](https://poser.pugx.org/sunnysideup/perfect-cms-images-uploader/license)](https://packagist.org/packages/sunnysideup/perfect-cms-images-uploader)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/perfect-cms-images-uploader/d/monthly)](https://packagist.org/packages/sunnysideup/perfect-cms-images-uploader)


## TL;DR

### Install and ...

set perfect-cms-images-uploader.yml:

```yml

# see: https://github.com/sunnysideup/silverstripe-perfect_cms_images/blob/master/_config/perfect_cms_images.yml.example 
# for an example of a PerfectCmsImagesDefinition

Sunnysideup\PerfectCMSImagesUploader\Admin\UploadManyImages:
    class_fields_matchers:
        Page:
            MatchingCodeFields:
                - URLSegment
                - SomeOtherID
            ImageRelationShips:
                - MyImageField: PerfectCmsImagesDefinition1
                - MyManyManyRelationField: PerfectCmsImagesDefinition2
                - MyHasOneRelation: PerfectCmsImagesDefinition2
        MyDataObject: 
            AnotherImageField:
                - MyImageField: PerfectCmsImagesDefinition3
                - MyManyManyRelationField: PerfectCmsImagesDefinition3
                - MyHasOneRelation: PerfectCmsImagesDefinition1       
```


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/perfect-cms-images-uploader
```

### Configuration



In the `_config` folder you will find the `perfect-cms-images-uploader.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `perfect-cms-images-uploader.yml.example` files into your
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
