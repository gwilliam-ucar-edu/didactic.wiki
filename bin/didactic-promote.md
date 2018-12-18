```text
NAME
    didactic-promote - Authorize/trigger a deployment outside a CircleCI job

SYNOPSIS
    didactic-promote --project=<user/repo> --release=<release_tag> --env=<env>                        [--user=<github_user>] [-v|--verbose]
    didactic-promote -h|--help

DESCRIPTION
    Authorize/trigger a project deployment using "didactic".
    
    This script is meant to be run outside a CircleCI job, from within
    a clone of the "didactic" repo. To run it successfully, you must
    have push permission the target branch in the "didactic-mgr" repo.
    
    The following arguments are currently supported:
    
    --project=<user/repo>
        The GitHub username-slash-reponame of a project that uses didactic.
    
    --release=<release_tag>
        A semantic version tag that identifies the existing target image.
    
    --env=<env>
        The new deployment environment.
    
    --user=<github_user>
        Use basic authentication when using the GitHub API, with the given
        GitHub user.
    
    -v|--verbose
        Be verbose.
    
    -h|--help
        Print this help text and exit.

ENVIRONMENT
    DIDACTIC_CFn
        The didactic configuration file.
    
    GH_TOKEN
       If given, a GitHub Personal API Token that will be used to authenticate.
    
    GH_USER
       If given, use basic authentication with the given user. Required if
       GH_TOKEN is not set and --user is not given.
    
```
