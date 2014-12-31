This plug-in allow Jenkins to notify _[ontrack](https://github.com/nemerosa/ontrack)_ about events like build creation, status of running job, etc... but also allows Jenkins to require information from _ontrack_.

It allows to run the following actions:

* creating a new build
* promoting an existing build
* validating an existing build according to the result of the build
* execute any arbitrary [DSL](https://github.com/nemerosa/ontrack/wiki/DSL)

## Setup

You can install the _Ontrack Jenkins plug-in_ on any Jenkins version starting from 1.580.

> The Jenkins application must run on a **JDK8** - as of today, the plug-in wouldn't even start on a JDK7 or older.

## Usage

To configure the build, go in _Manage Jenkins > Configure System_ and enter the following data in the _Ontrack configuration_ section:

* _Configuration name in ontrack_ — name of the Jenkins configuration _in Ontrack_ ; this configuration will be used to generated back links to the Jenkins instance you are configuring.
* _URL_ — base URL to the Ontrack instance
* _User_ and _Password_ — user used for the connection to Ontrack - this user must have enough rights for the actions it has to carry from within Jenkins. Usually, giving a _Controller_ role should be enough.

Five individual plug-ins are provided by the general _Ontrack plug-in_.

### Creating a build

Add _Ontrack: Build creation_ in the _Post build actions_ in order to create a build for an existing branch.

Parameters are the project name, the branch name and the name of the build to create. Each parameter can use `${VAR}` notations in order to get the value for a `VAR` environment variable or parameter.

### Promoting a build

Add _Ontrack: Promoted run creation_ in the _Post build actions_ in order to promote an existing build.

Parameters are the project name, the branch name, the name of the build to promote and the name of the promotion level. Each parameter can use `${VAR}` notations in order to get the value for a `VAR` environment variable or parameter.

### Validating a build

Add _Ontrack: Validation run creation_ in the _Post build actions_ in order to create a validation run for an existing build.

Parameters are the project name, the branch name, the name of the build to validate and the name of the validation stamp. Each parameter can use `${VAR}` notations in order to get the value for a `VAR` environment variable or parameter.

The status of the validation run depends on the Jenkins's build current result:

Jenkins | Ontrack
--------|--------
SUCCESS | PASSED
UNSTABLE | WARNING
ABORTED | INTERRUPTED
_Other_ | FAILED

### DSL step

Add _Ontrack: DSL_ in the _Build steps_ in order to run the Ontrack DSL in the build steps. The build will fail or succeed according to the result of the DSL.

See below for details about using the DSL.

### DSL notifier

Add _Ontrack: DSL_ in the _Post build actions_ in order to run the Ontrack DSL in the post build actions.

See below for details about using the DSL.

## DSL

## Implementation notes

All the plug-in actions rely themselves on the DSL language. Only the most basic and common actions (build creation, promotion, validation) have been extracted as separate actions.

Everything else should be encoded using the DSL step or action.
