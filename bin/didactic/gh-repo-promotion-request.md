```text
NAME
    gh-repo-promotion-request - Submit a deployment promotion request

SYNOPSIS
    gh-repo-promotion-request
    gh-repo-promotion-request -h|--help

DESCRIPTION
    This script implements the "deployment promotion request" component
    of the didactic framework. It submits a GitHub "pull request" that
    requests the addition of an image metadata file to the appropriate
    didactic-mgr project/environment branch.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

ENVIRONMENT
    CIRCLE_PROJECT_USERNAME
        The git project username.
    
    CIRCLE_PROJECT_REPONAME
        The git project reponame.
    
    DEPLOY_ENV
        The target deployment environment to promote to.
    
    IMAGE_METADATA
        The path to a local file containing image metadata.
    
    IMAGE_NAME
        The docker image name without registry, repository, or tag components.
    
    IMAGE_TAG
        The image tag to promote.
    
```
