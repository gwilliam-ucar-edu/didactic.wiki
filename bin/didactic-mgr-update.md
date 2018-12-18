```text
NAME
    didactic-mgr-update - Trigger a CircleCI build for a project repository

SYNOPSIS
    didactic-mgr-update
    didactic-mgr-update -h|--help

DESCRIPTION
    This script is meant to be run from a CircleCI build for the didactic-mgr
    repository; it is meant to be triggered when an image metadata file is
    committed to a "project branch". The script identifies the new image
    metadata file and triggers a CircleCI build in the corresponding project.
    
    The CircleCI workspace must have been initialized; see "didactic-init".
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

```
