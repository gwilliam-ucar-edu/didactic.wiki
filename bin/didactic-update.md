```text
NAME
    didactic-update - Update the didactic-mgr repo

SYNOPSIS
    didactic-update
    didactic-update -h|--help

DESCRIPTION
    This script is meant to be run from a CircleCI build for the didactic repo.
    It reads the "didactic.json" configuration file and ensures that all
    projects named in the file are appropriate configured in the "didactic-mgr"
    repository.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

ENVIRONMENT
    DIDACTIC_CF
        The didactic configuration file.
    
```
