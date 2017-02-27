You can initialize a LoopBack application in your terminal by typing `lb` or `lb app` and this will invoke the generator. The generator will go through a series of prompts to scaffold out your LoopBack application. Let's get started.

### What's the name of your application?

```bash
➜  workshop-band-app git:(master) lb

     _-----_     
    |       |    ╭──────────────────────────╮
    |--(o)--|    │  Let's create a LoopBack │
   `---------´   │       application!       │
    ( _´U`_ )    ╰──────────────────────────╯
    /___A___\   /
     |  ~  |     
   __'.___.'__   
 ´   `  |° ´ Y ` 

? What's the name of your application? (workshop-band-app) 
```

The first step is to name the application. I am going to call this application `band-aid`.

### Enter name of the directory to contain the project:

```zsh
? What's the name of your application? band-aid
? Enter name of the directory to contain the project: (band-aid) 
```

The next step is simply to choose the name of the directory that you are going to build out the application into. By default, it assumes you would like to create a new directory with the same name as the application that you have given in the previous step. Hitting enter will do so, but if you want to name your directory something else, you can do so here. If you have already created and are working from a directory that is the same name as your application, LoopBack will detect that and you can simply hit enter. In this case, my directory is `workshop-band-app` and while I am creating a `band-aid` app, so I will type `.` telling LoopBack to just build the application in the current directory.

_Note:_ If you had LoopBack create the directory for you, the terminal prompt will inform you that it created the directory and has navigated into that directory for building the application.

### Which version of LoopBack would you like to use?

![LoopBack Initialization step 3 - which version of LoopBack would you like to use?](assets/lb-step3.png)

LoopBack is now on version 3, but version 2 is still being supported. It is advised to use the current version of LoopBack (`3.x`) which is chosen by default.

### What kind of application do you have in mind?

![LoopBack Initialization - step 4 - what kind of application do you have in mind?](assets/lb-step4.png)

The user is presented with 4 options as starting points for scaffolding a LoopBack application.

- api-server (A LoopBack API server with local User auth)
- empty-server (An empty LoopBack API, without any configured models or datasources)
- hello-world (A project containing a controller, including a single vanilla Message and
 a single remote method)
- notes (A project containing a basic working example, including a memory database)

We will choose the default option as it is useful to have a built-in User model to extend from when building our model for our users.

_Note: as alluded to above, it is discouraged to use the base model directly. Instead, you always should extend built-in models so they may be reused without adverse effects._

_Protip: in the command line, you can type `j` or `k` to navigate up or down._

### Scaffolding application and running `npm install`

![LoopBack Initialization - step 5 - scaffold, npm install](assets/lb-step5.png)

At this point, your application has been scaffolded and then the generator runs `npm install` to retrieve all of your external dependences. This may take a moment, depending on your internet connection. Do not be alarmed by the many modules that are installed. Node.js has a large ecosystem of many small modules, in an effort to reduce duplication of effort. NPM, the node package manager, handles these modules in a smart and efficient manner.

Once the installation of external modules is complete, you will see a listing of these modules in a tree structure.

### Handy next steps for your convenience

![LoopBack Initialization - step 6 - next steps](assets/lb-step6.png)

At this point, your application foundation is ready. The terminal outputs some helpful next steps to continue development. The first being to `cd` (change directory) into the directory of your application. You are also given the command to create your first model which will be used to build the corresponding API. And you are also told how to run your application. Let's move along to the model/API step.

**Next Step:** [Create a model](01-first-model.md)
