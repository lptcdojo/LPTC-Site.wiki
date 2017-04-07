## Introduction

BeattCMS addons are written in php and interact with pages through the addon api based on the hook principable 

## Manager

The manager controls the inclucion of addons into pages, only some pages current support it they are
* Page
* Pages
* Publish

## Api 

The addon api works on the hook system whereby pages themselves setup hooks 

    $api->do_actions("x")

that you can then reference to through 

    $api->add_action("x", function(){
    
    });

current hooks include:

* isAllowed - Runs at the start of pages, should be used to do extra authentication
* createdPage - Runs when the user creates a new page¨
* Pages_Select - Runs befoer


## Setting up a addon

Addons are composed of at minimum two files
1. Manifest.json
2. A .php file

The process is very similar to making a chrome plugin

### Manifest 

Create a text file and save it as `manifest.json`

Then set it up as 

    {
        "name":"MyAddon",
        "description":"My first addon",
        "content_scripts":[
            "matches":["x.php", "y.php"],
            "scripts":["z.php"]
        ]
    }

### .php file

First set up the addon api 

    $api = new api();

now you can register an action

