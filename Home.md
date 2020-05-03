# Welcome to the OGX.CLI wiki!

![alt](https://repository-images.githubusercontent.com/76366703/6b5aa000-113d-11ea-8801-2949c79dabef)

## About
> `OGX.CLI` is a command line interpreter for OGX.JS. Upon installation, it will download the latest version of OGX.JS. Then, it allows you to create views, templates, controllers and stages and automatically create the files for you and add them to the `app.json` file and/or index.html in the `www` folder. Also, you can auto compress and restore css and js files and take care of the linking. **This CLI is for OGX.JS version 1.1 (not compatible with 1.0)**

## Install

      npm init
      npm -i @globules-io/ogx.cli -g


## Commands

### Help
> To display help and specific command help

      ogx help
      ogx help create

### Create

> To create files and set them up in your OGX.JS project

      ogx create view MyView
      ogx create template MyTemplate
      ogx create stage MyStage
      ogx create controller MyController

### Delete

> To delete files and unset from in your OGX.JS project

      ogx delete view MyView
      ogx delete template MyTemplate
      ogx delete stage MyStage
      ogx delete controller MyController

### Images

> To lists and link for preload your `www/img` folder, in your OGX.JS project

      ogx images

### sounds

> To lists and link for preload your `www/snd` folder, in your OGX.JS project

      ogx images

### Compress

> Back up and compress files contained in the following folders, then links the compressed files in `index.html`

     www/css/bin
     www/css/views
     www/css/stages
     www/js/bin
     www/js/views
     www/js/controllers
     www/js/stages

### Restore

> Restore files contained in the following folders, then links the uncompressed files in `index.html`

     www/css/bin
     www/css/views
     www/css/stages
     www/js/bin
     www/js/views
     www/js/controllers
     www/js/stages




