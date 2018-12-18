```text
NAME
    didactic-init - Initialize "DIDACTIC" script framework in a CircleCI workflow

SYNOPSIS
    didactic-init
    didactic-init -h|--help

DESCRIPTION
    This script initializes the workspace in a CircleCI workflow for the
    "DIDACTIC" framework. It installs additional software, configuration,
    and data files as needed, and supplements the $INIT_RC file with
    definitions of environment variables used by the other didactic commands.
    Software is installed under $LOCAL_BIN. Configuration and data files are
    installed under $STATEDIR.
    
    If successful, the script writes the value of ${INIT_RC} to standard
    output.
    
    See DIDACTIC.md.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

ENVIRONMENT
    CIRCLE_PROJECT_REPONAME
        The name of the GitHub repo for the current project. Set by
        CircleCI.
    
    CIRCLE_PROJECT_USERNAME
        The owner of the GitHub repo for the current project. Set by
        CircleCI.
    
    CIRCLE_TAG
        The release tag that triggered the current CircleCI workflow.
        Set by CircleCI in "tag builds". This must be set.
    
    CITOOLS_REPO
        If given, the URL of the CITOOLS repository. Default is
        https://github.com/NCAR/citools.git.
    
    CITOOLS_TAG_DEFAULT
        If given, the git tag to use when checking out CITOOLS repository.
        Default is master.
    
    IMAGE_NAME
        The name of the target docker image. If not set, 
        ${CIRCLE_PROJECT_REPONAME}" is used.
    
    IMAGE_REGISTRY
        The docker image registry name. If not set, "registry-1.docker.io"
        is used.
    
    IMAGE_REPO
        The docker image repository name. If not set, ${IMAGE_REPO_DEFAULT}" is
        used.
    
    INIT_RC
        The name of the file containing environment variable definitions (see
        FILES). This should be set, but /tmp/workspace/state/init.rc will be used if
        it is not.
    
    LOCAL_BIN
        The directory where additional software should be defined for use by
        CircleCI jobs. If not set, the script's own directory
        will be used if it is not.
    
    STATEDIR
        A workspace subdirectory in which state information can be stored
        for sharing among jobs. This should be set, but /tmp/workspace/state
        will be used if it is not.
    
    WORKSPACE
        The root-level workspace directory. This should be set, but
        /tmp/workspace/bin/.. will be used if it is not.
    
FILES
    ${INIT_RC}
        A file that can be sourced at the start of CircleCI "run" job
        steps to set environment variables. The "init" command in this
        script will append environment variable definitions to this file.
    
    didactic.json
        The main configuration file.
    
```
