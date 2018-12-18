```text
NAME
    autodeploy-check - Check if the current image can be auto-deployed

SYNOPSIS
    autodeploy-check
    autodeploy-check -h|--help

DESCRIPTION
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

ENVIRONMENT
    AUTODEPLOY
        A list containing the names of all environments to which manually
        build images can be deployed without an explicit (manual) authorization
        step.
    
    AUTODEPLOY_AUTOBUILT
        A list containing the names of all environments to which automatically
        build images can be deployed without an explicit (manual) authorization
        step.
    
    DIDACTIC_CF
        The project-specific didactic configuration file.
    
    DEFAULT_DEPLOY_ENV
        The default deployment environment.
    
    DEPLOY_ENV
        The target deployment environment.
    
    PRERELEASE_ENVIRONMENTS
        A list of valid prerelease environment names.
    
    PRODUCTION_ENVIRONMENT
        The name of the production environment.
    
    TRIGGER_TYPE
        Set to "automatic" if the CircleCI build was triggered by an automated
        process and not human action; "manual" otherwise.
    
```
