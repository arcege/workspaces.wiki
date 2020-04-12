# Welcome
Workspaces is an answer to a very simple problem at the company I work for: working in a single ~/workspace, when there is a need to be working with different toolsets, different releases, different environments.

* Installation/Upgrade
* Operations
* Commands
* Hooks and plugins
  * Packaged plugins
* Configuration management
* Examples

## Licensing
Please consult the LICENSE.txt file in the source or distribution. This software is copyright; beyond that, have fun with it.

## Installation/Upgrade

### Installation
The installation program will install the software and initialize the application, creating the ~/workspaces structure.

There are four possible arguments: "upgrade", "ignore", "replace" and "erase". See below for more information.

`$ ./install.sh [option]`

Without an argument, the program will determine if the application has been installed before. If so, it will switch to an upgrade; if not, then the default is 'ignore'.

See the initialize operation for information on what happens at that time.

What to do with the 'workspace' directory
There are three modes to handling an existing ~/workspace directory.

* ignore - the existing directory is ignored and the ~/workspace symlink is not created. This is the default.
* replace - the existing directory is moved in place of the "default" workspace. The symlink is created to point to that workspace.
* erase - Remove the existing directory and create the symlink as normal.

### Upgrade
As of 0.2.8.2, there is an 'upgrade' command which will perform an upgrade on the installed software. The software is updated to the latest version. if another version is desired, the version can be given on the command-line.

`ws upgrade`

or

`ws upgrade 0.2.8.1`

## Operations

The software is a close collection of shell functions and variables with
source'd scripts acting as hooks.

A shell function called `ws` manages the workspaces and the current
shell's configuration.  Similar to pushd/popd, a stack is maintained with
past context maintained.

### Entering and leaving

A workspace is new environment for the shell - a new shell is not spawned,
only the values in the shell are changed, as well as running possible
commands via [hooks](#Hooks).

The `$WORKSPACE` environment variable is set to the root directory of
the workspace being entered.  It is restored to the previous value in
the context (see below) being popped off the stack.

#### Entering

When entering a workspace, the `$WORKSPACE` EV is set to the
workspace directory (`/workspaces/*name*`).  The shell's current
working directory is changed to the workspace.
And the [enter hook](#enter-hook) is called.  Before all this,
the [leave hook](#leave-hook) is called.

The [context](#Context) before entering the workspace is pushed into
the stack.

#### Leaving

First, the [leave hook](#leave-hook) is called.  The top of the stack
is popped with the last context.  If the context has a workspace,
that current is set to that workspace.  Otherwise, the WORKSPACE
is set with the previous value.  The directory in the last context
is used to change the shell to that directory. Finally, the
[enter hook](#enter-hook) is called.

### Context

The context is the workspace and current working directory.  These are
placed on the stack when a workspace is entered and the last context is
popped off the stack when leaving a workspace.

### ~/workspace symbolic link

To keep the original thought of the need for this app(let), the ~/workspace
directory is changed to a symbolic link which points to a workspace.

Which workspace the symlink points to can be changed with the
[relink operation](#relink-command).

### Creating and destroying

When the application is first installed, a single `default` workspace
is created.  New workspaces can be created and destroyed on demand.

#### Creation

Creating a generic, empty workspace is easy.  But with hooks and configs,
creating a workspace can set up everything need, from checkout out source
code, to installing software, to creating anxillary environments
(e.g. virtualenvs).

At its simplest, a new workspace is a directory under `~/workspaces/` with
a `.ws` subdirectory containing hooks and configuration values.

#### Destruction

Destroying a workspace removes the workspace directory and its contents.
If the current workspace is the one being destroyed, the shell will
leave the workspace first.  Just before the directory is deleted, the
[delete hook](#delete-hook) will be called.  If the ~/workspace
symlink points to this workspace, then the symlink will be deleted.
I can be reconnected using the [relink operation](#relink-hook).

### Hooks

On certain events, hook scripts are called.  Variables from config.sh are
set during for the duration of the hook script, being unset at the end.

### The .ws directory

There are two sets of `.ws` directories.  One in the ~/workspaces
directory with global settings and hooks, and one in each
workspace directory, with settings and hooks for just that workspace.

## Commands

Note that `ws` without a command acts like `ws enter`. So `ws` acts as
`ws current` and `ws *name*` behaves as `ws enter *name*`.

### Primary commands

### enter command

Enter a workspace.

`ws enter [*name*]`

When an argument is given, the `enter` command will set the WORKSPACE
environment variable to the workspace directory and change the shell's
working directory there.

As a pre-operation, the hook files are run with the 'leave' argument. And
as a post-operation, the hook files are run with the 'enter' argument.

If no argument is given, then the function is the same as the `current`
command, showing the current workspace name.

Entering a workspace, places the previous context on a stack, this context
includes the workspace and the current working directory.  These are used
when leaving a workspace.

### leave command

Leave the current workspace.

`ws leave`

Leave the current workspace, if entered.  Unset the WORKSPACE and return
to the directory before the `enter` command was called.

As a pre-operation, the hook scripts are run with the 'leave' argument.
And as a post-operation, the hook files are run with the 'enter' argument.

As mentioned with the `enter` command, the previous context is popped off
of a stack, that includes the workspace and the previous working directory.

### create command

Create and enter a new workspace.

`ws create [-p|--plugins ALL|*plugins*] *name* [*cfg*\*] ...`
`*cfg is either var=value or filename of var=value entries`

The `create` command is very simple, the workspace directory is created,
a default (empty) hook script named ".ws/hook.sh" is placed there, and the
workspace is entered (as with the `enter` command).

As a post-operation, the hook scripts are run with the 'create' argument.
This is performed before the `enter` operation.

The create command also takes as optional arguments, either a
filename with contents to be appended to the .ws/config.sh script or an
assignment in the form VAR=VALUE.  The variables are available to the
'create' hook call.  Variables in the file are automatically added to
the \_wshook\_\_variables registry variable.  Multiple values can be
given cumulatively.

Plugins added to the workspace can be specified with the `-p` or `--plugins` options.

### destroy command

Leave (if current) and remove a workspace and its contents.

`ws destroy *name*|-`

When a workspace is no longer needed, it can be destroyed.  This involved
deleting the workspace directory and if the ~/workspace link points there,
removing it as well.

If the current workspace is being destroyed, then a `leave` operation is
performed as well.

As a post-operation, the hook scripts are run with the 'destroy' argument.
This is performed after the `leave` operation, if performed.

### current command

Show current workspace.

`ws current`

The workspace name is displayed; this is the same as the `enter` command
with no arguments.

### relink command

Reset the ~/workspace symlink.

`ws relink [*name*|-]`

The ~/workspace symbolic link points to one of the workspace directories.
This command can change to the current workspace, if not argument is given,
or to the specified workspace.

### list command

Show existing workspaces.

`ws list [-q|--quiet]`

Display a list of the workspace names.  The workspace to which ~/workspace
is pointing will be indicated with a commat symbol ("@").  The current
workspace is indicated with an asterisk ("\*").

### stack command

Show workspaces on the stack.

`ws stack`

Display the workspaces on the current stack.  Markings are the same as the `ws list` command.

### config command

Manage configuration values.

`ws config list *name*|-|--global [-q|--quiet|-v|--verbose]`

`ws config get *name*|-|--global *name*`

`ws config set *name*|-|--global *name* *value*`

`ws config del *name*|-|--global *name*`

`ws config search *term*`

`ws config load *name*|-|--global *filename*`

The variable settings in the global and per workspace config database can be managed
through this routine.   There were three basic forms of the command: list, del and
get, and set.  There are also the search and load subcommands, which are used less often.

In each, the *name* is either the name of a workspace, '-' (current workspace) or '--global'.

The 'list' subcommand will show the variable names in that config db; with the verbose option, the variables and values are shown.

The 'del' and 'get' work as expected, requiring a variable name.

The 'set command will add a new variable or replace the value of an existing one.

The 'search' will find the term in each workspace and show the results.

The 'load' command will parse the file as var=value pairs and load them into the workspace using ws+config+set as above.

More information is given about the [configuration system](Config) elsewhere.

### hook command

Manage global and per-workspace hooks.

`ws hook copy -|--global|--skel|*wsname* -|wsname`

`ws hook edit -|--global|--skel|*wsname*`

`ws hook load -|--global|--skel|*wsname* *filename*`

`ws hook run`

`ws hook save -|--global|--skel|*wsname* *filename*`

Change the global, skeleton or per-workspace hook scripts.  Copy between workspaces, edit a hook script,
load and save externally.

The `ws hook run` will perform the 'leave' and 'enter' hooks for the current workspace - think of it as a reset.

### plugin command

Manage plugins (installable hooks).

`ws plugin available`

`ws plugin install [-f] [-n *name*] *filename*`

`ws plugin uninstall *name*`

`ws plugin list *wsname*|--all`

`ws plugin add *wsname* *name*...`

`ws plugin remove *wsname* *name*...`

`ws plugin show [-q]`

Manage plugins, installable hooks, and which workspaces are would use them.

The "available", "install" and "uninstall" manage installing the plugins at the global level.  Installed plugins are not automatically available to workspaces; they needed to be added.  A plugin named "ALL" is not allowed as it is a keyword for the "add" and "remove" commands.

The "list" command will display the plugins added to a workspace; the "--all" option will show for all workspaces.  The "ALL" name will add or remove all available plugins.  The "-" alias can be used in place of the current workspace.

The "show" command is used internally to find the plugin config variables.

### help command

Display help information.

`ws help`

Display command usage.

### version command

Display version number.

`ws version`

Display current version of the app.

## Admin commands

### logging command

`ws logging [reset|show|*N*|*file*]`

Change the debug level or the output.  The default location is `~/workspace/.log` and the default level is 0.  High levels are increased verbosity.

Give a number as the argument to change the level, give a filename to change the location.  With no argument, the level and location is shown.

### versions command

Display available releases.

`ws versions [clear]`

List the available versions on the distribution server.  These are cached, which ages after one day.  The cache can be cleared using the 'clear' argument.

### upgrade command

Upgrade to latest release

`ws upgrade [*version*]`

Perform an upgrade of the software from the distribution server.  A specific version to update to can be given on the command line.

### reload command

`ws reload [*file*]`

Reload the software after an upgrade.  This will reload the app from where it was first read from.
Optionally, the location of the app file could be specified on the command line.

Unless changed on the command-line, the location used to read the last app will be reused.

### initialize command

Create the app structure.

`ws initialize [*directory*]`

Create the ~/workspaces/ directory. Create a 'default' workspace.  Relink
~/workspace symlink to the 'default'.  Update the global hook script ~/.ws.sh.
This operation is performed by the install scrip

### release command

Uninstall the application.

`ws release [-h|--help] [--full] [-y|--yes] [*name*]`

Remove the workspaces structure and all the associated files.  If a workspace name is given, that is moved in place of the ~/workspace symlink.  if `--full` is given, then remove the installation and the software from the shell.

### use command

Change to a different application root.

`ws use *rootdir* [*wsname*]

Change to a different workspaces structure.  Leave the existing workspace, running hooks, before changing.  The stack is cleared.  if a workspace name is given, then attempt to enter the workspace in the new structure; the bottom of the previous stack is pushed onto the stack in the new structure.

### validate command

`ws validate`

An internal command, this should correct any issues found with the app.

### state command

`ws state`

Show internal information about the current state of the application.

## Hooks and plugins

There are two mechanisms for performing user operations: hooks are user modified scripts run during the normal operation of the application.  Plugins are prefabricated scripts, coming with the product, or externally that can be installed and added to a workspace.

## Commands vs operations

The base commands may run one or more hooks or plugins based on operations that are performed.  While the operation names are the same as the command names, the purposes are different.

* enter operation - called after both the "enter" and "leave" command internals are performed
* leave operation - called before both the "enter" and "leave" command internals are performed
* create operation - called after the "create" command internals are performed, but before the implicit "enter" command
* destroy operation - called before the "destroy" command internals are performed, but after the implicit "leave" operation

There is one condition where hooks are not called: if there is no active workspace and the operation is either "enter" or "leave".  At this point, there is no workspace to perform against.

## Execution

Each hook is executed with `source`, not in a separate process.  The basic structure of the scripts is a case statement with the four types of operations.  The order the hooks called is:

1. global hook
1. workspace hook
1. plugins added to the workspace

## Hooks
Hooks allow the application to run user-defined code.

There are four separate hook operations.  Multiple hook operation may be called on a single command; for example, entering a workspace will first run the 'leave' hook in the old workspace before running the 'enter' hook in the new workspace.

Hooks are shell scripts that are source'd, variables can be set, unset or changed.  Variables from the [configuration](Config) are available, but removed at the end.

Hooks can be used to checkout code, set environment variables and switch configurations.  See [examples](Examples) for more ideas.

## Types of hooks

### Global hook

At the top of the application structure, in the `~/workspaces/.ws/` directory, there is a `hook.sh` script. This script will be called on each operation, before the workspace hook script and before plugins.

### Workspace hook

After the global hook has run, the `~/workspaces/{wsname}/.ws/hook.sh` script is run within the shell.

### Skel hook

Alongside the global hook, is a hooked called `skel.sh`.  When a workspace is created, this is copied into the workspace hook.  Changes to the skel.sh script will get propagated to new workspaces, but not existing workspaces.

### Editing hooks

The `ws hook edit` command can edit the above hooks.

* `ws hook edit --global`  - edit $WS_DIR/.ws/hook.sh
* `ws hook edit --skel`  - edit $WS_DIR/.ws/skel.sh
* `ws hook edit -`  - edit $WS_DIR/*current*/.ws/hook.sh
* `ws hook edit {name}`  - edit $WS_DIR/*name*/.ws/hook.sh

## Plugins

A plugin is a prefabricated hook that can be installed and then added to the workspace.
Like hooks, plugins are often controlled by the configuration variable settings in the workspace or in the global settings.

Plugins are called after the hooks, in lexicographic order.  Plugins should behave like hooks, responding to the same wshook variables above.

Unlike workspace hooks, which are distinct copies of the skel.sh file, change to the plugin immediately affect all workspaces the plugin is added to.

## Types of operations

### create

Called at the end of the "create" command, after the [configurations](Config) have been assigned to the local database.

Inside a hook, since the workspace has not been entered, the `$WORKSPACE` variable has not been set.  Use the `$wshook__workspace` variable instead.

### destroy

Called before the workspace is deleted, after leaving the workspace, if it was the current.  As with the `create` hook operation, the `$wshook__workspace` variable should be used instead of `$WORKSPACE`.

This is especially important in the case of "delete", where the current workspace may not be the workspace being deleted.

### enter

The "enter" hook is called in two situations:

* At the end of the "enter" command, after the current working directory and WORKSPACE variable have been set.
* At the end of the "leave" command, if the previous context is was in a workspace, after changing the directory to the previous location.

### leave

Like the "enter" hook, this is called in two situations:

* At the beginning of the "enter" command, before the context changes.
* At the beginning of the "leave" command, if in a workspace, before the context is popped from the stack.

## Hook variables

There are a set of variable defined during the execution of a hook and are undefined outside.

* wshook__op  - the operation being performed: "create", "destroy", "enter", "leave".
* wshook__workspace  - the workspace directory being operated on; this may not be the same as
`$WORKSPACE`.
* wshook__configdir  - the `.ws` directory inside of the workspace directory.
* wshook__variables  - configuration variables to be unset when finished calling hooks and plugins.

The extent of configuration variables are also only for the duration of the hook and plugin calls.

## Guidelines

There are a few considerations to take into account when writing/modifying the hook scripts or creating your own plugin script.

* Hooks operations are paired: create/delete and enter/leave.  What is set in one, should be unset in the other.  For example, if setting the JDK, unset it when leaving.  This will ensure one configuration will not bleed into another.
* Create/delete should perform destructive operations, not enter/leave.  For example, repositories should not be removed when leaving a workspace, only when destroying one.
* If installing software on create, uninstalling on delete may not always be prudent.

Here is a scenario to illustrate.  I set JAVA_OPTS in a enter operation, but do not unset in the leave operation.   When I enter one workspace, the JAVA_OPTS are set correctly.  When I leave the workspace, the JAVA_OPTS has not been unset.  So if Java is called again, the settings from the workspace I left are still in use.

Here is another scenario where uninstalling software may not be a good idea.  We install nodejs 4.2.2 using nvm in one workspace.  In another workspace we also install 4.2.2 (which does not do anything).  If the hook was to remove 4.2.2 when one of the workspace is destroy, then it may be in an invalid state in another shell using the other workspace.

Similarly, source repositories within the workspace will be deleted when the workspace directory is.

## Hook script

```
#!/bin/bash
# this is sourced by `ws` (workspaces)
# commands could be run and the environment/shell could be modified.
# anything set by the enter operation should be wound back by leave;
# similarly, anything set by create should be removed by destroy.

# any variables you use here should be unset at the end; local
# would not work as this is source'd
case ${wshook__op} in
    # the current context is NOT this workspace
    create)
        for reponame in $Repos; do
            git clone git@github.com:user/${reponame}.git $wshook__workspace/${reponame}
        done
        unset reponame
        [ -n "$VENV" ] && mkvirtualenv $VENV
        [ -n "$NODE" ] && command -v nvm && nvm install $NODE
        ;;

    # the current context is NOT this workspace
    destroy)
        [ -n "$VENV" ] && rmvirtualenv $VENV
        ;;

    # the current context IS this workspace
    enter)
        [ -n "$VENV" ] && workon $VENV
        if [ -n "$NODE" ] && command -v nvm; then
            nvm use $NODE
            export NODEJS_VERSION=$NODE
        fi
        ;;

    # the current context IS this workspace
    leave)
        [ -n "$VENV" ] && deactivate
        if [ -n "$NODE" ] && command -v nvm; then
            nvm use system
        fi
        ;;
esac
```

Note that some of the above functionality have been moved to plugins.

## Packaged plugins

### bitbucket

Perform operations on Mercurial clones from Bitbucket

On create, clone repositories in bitbucket_repos in the workspace

On enter, perform pull in each bitbucket_repos

On leave, perform push in each bitbucket_repos

#### configuration variables

* bitbucket_repos - list of repository names under {org}, e.g. "repo1 repo2 repo3"; no default
* bitbucket_org ({org}) - organization in Bitbucket where repositories are found, e.g. "Arcege"; no default
* bitbucket_pull_on_enter - if non-empty (true), perform a hg+pull when entering; default is empty value
* bitbucket_push_on_leave - if non-empty (true), perform a hg+push when leaving; default is empty value

### cdpath

Add $WORKSPACE to the CDPATH variable, change which directory `cd` believes is the home directory when used alone to $WORKSPACE.  Change to a directory relative to $WORKSPACE upon entering.

#### configuration variables

* cdpath_startdir - directory to change to (relative to $WORKSPACE) when entering; no default

### github

Perform operations on Git clones from Github

On create, clone repositories in github_repos in to the workspace

On enter, perform fetch in each github_repos

On leave, perform push in each github_repos

#### configuration variables

* github_repos - list of repository names under {org}, e.g. "repo1 repo2 repo3"; no default
* github_org ({org}) - organization in Github where repositories are found, e.g. "arcege"; no default
* github_fetch_on_enter - if non-empty (true), perform a git+fetch when entering; default is empty value
* github_push_on_leave - if non-empty (true), perform a git+push when leaving; default is empty value

### java

Setup JAVA_HOME environment variable on enter and unset on leave.  Add $JAVA_HOME/bin to the front of the path.

#### configuration variables

* JAVA - location of JDK/JRE installation, e.g. /opt/jdk1.8.0_144; no default

### nvm

Setup a specific version of nodejs.

On create, install nodejs version.

On enter, use nodejs version and set NODEJS_VERSION environment variable

On leave, use system version and unset NODEJS_VERSION

#### configuration variables

* NODE - the nodej version

### virtualenv

Create a virtual environment inside the workspace, $WORKSPACE/.venv.

On create, create a virtual environment named ".venv" inside the workspace.

On enter, activate the virtualenv inside the workspace.

On leave, deactivate the virtual environment.

Automatically deleted when the workspace is destroyed.

#### configuration variables

* virtualenv - if non-empty (true), create and enter a virtualenv, default is empty value

### virtualenvwrapper

Create virtual environment (in WORKON_HOME), activating and deactivating when using the workspace.

#### configuration variables

* VENV - name of virtual environment
* VENV_shared - if non-empty (true), do _not_ delete when workspace is destroyed.

## Configuration management

## Examples

### CDPATH and cd HOME

Within a workspace, it might be nice for the shell to treat the workspace
directory as the home directory.  For example, running `cd` be kind of an
alias for `cd $WORKSPACE`.  Similarly, appending the workspace to the CDPATH
variable.  The 'leave' hook would unset this.

*global*/.ws/hook.sh:

    enter)
        export CDHOME=$WORKSPACE
        cd () { [ $# -eq 0 ] && buildin cd ${CDHOME} || builtin cd "$@"; }
        ;;
    leave)
        unset $CDHOME
        [ $(type -t cd) = 'function' ] && unset cd
        ;;

### Clone repositories ###

As an example, cloning this repositories by default in a new workspace,
that can be done by changing the skel.sh and a variable in config.sh.

config.sh:

    Repositories=https://bitbucket.org/Arcege/workspaces
    scm_type=hg

skel.sh:

    create)
        for repourl in Repositories; do
            ${scm_type} clone $repourl $_wshook_workspace/${repourl##*/}
        done
        ;;
    # repositories will be removed with the workspace directory


### Setup VirtualEnv ###

skel.sh:

    create) virtualenv $_wshook__workspace/.venv;;
    enter)
        [ -d $_wshook__workspace/.venv ] && . $_wshook__workspace/.venv/bin/activate
        ;;
    leave)
        [ -d $_wshook__workspace/.venv ] && deactivate
        ;;

### Select/install NodeJS ###

config.sh:

    NODEJS_VERSION=0.12

skel.sh:

    create) nvm install ${NODEJS_VERSION};;
    enter) nvm use ${NODEJS_VERSION};;
    leave) nvm use system;;

##### Copyright @ 2017 Michael P. Reilly. All rights reserved. #####