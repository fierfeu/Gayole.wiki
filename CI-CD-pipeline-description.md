# overview
After having using Travis-ci and heroku I moved to aws and then use aws code pipeline service.

All travis-ci and heroku configuration files are still in code base : 
* travis yml file : [here](https://github.com/fierfeu/Gayole/blob/master/.travis.yml)
* heroku configuration file : [here](https://github.com/fierfeu/Gayole/blob/master/Procfile)

# AWS code pipeline description

the overview of aws code pipeline is given by the following image.

![code pipeline overview](https://github.com/fierfeu/Gayole/blob/master/Documentation/2021-03-21%20(2).png) 

We'll describe each phases in the following paragraphes. 

## source phase

the entry point is only github from gayole repo and only master branch. Each evolution on master branch will launch a new pipeline release.

this phase create an artifact used as entry point for build and prestaging. it's called : SourceArtifact

## build phase

this build phase is associated to a build conf file : [buildspec.yml](https://github.com/fierfeu/Gayole/blob/master/buildspec.yml).

beware that time to execute code and test is much more monger than in local some e2e test needs more than 20s to succeed. 

in this phase, we perform unit and e2e tests and a calculation of coverage wich must be at least of 95%.
the connection to coverall is not working with aws for the moment.

if every tests succeed then we create an artifact called BuildArtifact wich contains only production code. it is the one to use for the deploy phase.

## pre staging test

this phase is devided in 3 steps : pre-staging building env step, a manual validation as today jmeter tests are not automaticly launch localy (work to be done) and finally a env destruction phase. becarefull if the manual step is not validated it is necessary to terminate manually the pre-staging env.

### pre-staging construction

this step use codebuild project assiociated with a build conf file : [pre-stagingBuild.yml](https://github.com/fierfeu/Gayole/blob/master/pre-stagingBuild.yml)

We're using eb cli to clone the production env and deploy all the source code on it (just for the case when we decide to performe jmeter tests on this environment automaticly). deploying BuildArtifact could be usable if we stay with manual tests.

### manual validation

nothing to say except to repeat that : if the manual step is not validated it is necessary to terminate manually the pre-staging env.

### pre-staging terminate step

this step use a codebuild project assiociated with the file [pre-staging-terminate.yml](https://github.com/fierfeu/Gayole/blob/master/pre-staging-terminate.yml)

we're using eb cli to terminate the cloned environment created during the first step.

un tips important sur le fichier de configuration afin d'éviter lors de la commande eb init to have request for keyboard instruction the -- platform option is used to invalidate any needs of keyboard interaction.

## deploy phase

we're using code deploy to the production elasticbean instance to deploy BuildArtifact in Gayole-env plateforme wich is assiociated to Gayole project.