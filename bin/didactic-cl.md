```text
NAME
    didactic-cl - Client interface to didactic

SYNOPSIS
    didactic-cl --register-image
    didactic-cl --check-authorization
    didactic-cl --register-deployment
    didactic-cl --request-promotion
    didactic-cl -h|--help

DESCRIPTION
    This script is meant to be run by a didactic client from a CircleCI build.
    It acts as an adapter to underlying scripts.
    
    The CircleCI workspace must have been initialized; see "didactic-init".
    
    The following arguments are currently supported:
    
    --register-image
        "Register" the current docker image; this maps the source release tag
        to the image so that the image can be retrieved by subsequent CircleCI
        jobs.
    
    --check-authorization
        Check whether the indicated image is authorized for deployment to the
        target deployment environment (identified by the DEPLOY_ENV
        environment variable. If it is authorized, write details of the
        authorization to standard output and return 0. If it is not authorized,
        return 1.
    
    --register-deployment
        Notify didactic that an image has been successfully deployed (or
        more specifically that the image has been tagged with a deployment
        environment in its shared registry).
    
    --request-promotion
        Submit a request to authorize an image for deployment to the target
        deployment environment.
    
    -h|--help
        Print this help text and exit.

ENVIRONMENT
    DEPLOY_ENV
        The target deployment environment.
    
    IMAGE_METADATA
        The local path where didactic stores the image metadata file.
    
    IMAGE_NAME
        The default name of the image metadata file. Used if the
        <image_metadata_file> is not given.
    
```
