```text
NAME
    gh-release - Map image metadata files using Github "release assets"

SYNOPSIS
    gh-release --init|--find|--register
    gh-release -h|--help

DESCRIPTION
    This script implements the "image/version mapping" component of
    the didactic framework using GitHub "release assets".
    
    The CircleCI workspace must have been initialized; see "didactic-init".
    
    The name of a metadata file asset is the "<image_name>:<image_tag>".
    
    The didactic framework prescribes that release objects have the following
    attributes:
     - The associated tag ("tag_name") is a valid semantic version string.
     - If the tag has a pre-release component, it must be an approved name;
       approved names can be defined in the PRERELEASE_ENVIRONMENTS
       environment variable.
     - The release *name* is the release *tag* without a prerelease
       component (e.g. if the tag is "1.0.0-test+build1", the name is
       "1.0.0+build1".).
     - The release is associated with a specific commit SHA (not a branch).
     - When an associated image is deployed, an image metadata file is
       uploaded as an asset to the release and given the name
         <image_name>--<source_version>-<timestamp>[<image_qualifier>], where
       <image_name> is the docker image name without repository, repo, or
       tag components, <source_version> is the "major.minor.patch" part of
       the release tag, <timestamp> is a compact UTC timestamp indicating the
       image creation time, and <image-qualifier> is the metadata portion of
       the release tag (if not empty, and with its leading "+" replaced with
       "-"). (Note that  is used to separate the <image_name> from the
       rest of the name because GitHub has a (undocumented?) restriction on asset
       names: punctuation other than ., -, _ is silently mapped to . on upload.)
     - If there is no metadata file asset corresponding to the current
       release tag, the release tag must have a "prerelease" component.
    
    The following arguments are currently supported:

    -h|--help
        Print this help text and exit.

    --init
        Verifies that the GitHub release object exists and is configured
        correctly. It is generally executed at the start of a CircleCI
        workflow.
     
        If either of the first two prescriptions described earlier is invalid,
        the script will write an error message and exit with return code 1,
        which should cause the invoking CircleCI job to fail.
    
        It will enforce the remaining prescriptions by modifying the release
        object if necessary.
    
        In the case of the last prescription, if the release tag needs to be
        changed from a "production deployment" tag, the new tag will use
        the default deployment environment. In this case, the rc file will
        run "exit 1" after making the change to the release object and
        deleting the old tag; note the change of tag should trigger a new
        CircleCI job with the new tag.
        
    --find
        Check if there is an image metadata file registered with didactic for
        the current release tag. If so, download the file to ${IMAGE_METADATA}
        and print the image tag to standard output.
    
    --register
        Register a new image metadata file with didactic.
    
ENVIRONMENT
    CIRCLE_SHA1
        The git revision SHA1 hash for the current project source release.
    
    DEFAULT_DEPLOY_ENV
        The default deployment environment.
    
    DEPLOY_ENV
        The target deployment environment.
    
    IMAGE_METADATA
        The path of a local directory for image metadata files.
    
    IMAGE_NAME
        The image name, which is used as the name of the metadata file.
    
    IMAGE_QUALIFIER
        An optional string used to distinguish different builds of the same
        source revision. It is the "metadata" part of the release's semantic
        version string, with "-" in place of the leading "+".
    
    IMAGE_TAG
        The unique tag for the image. Must be set when registering.
    
    PRODUCTION_ENVIRONMENT
        The name of the production environment.
    
    RELEASE_TAG
        The target release version tag, which must be a semantic version
        string.
    
    SOURCE_VERSION
        The semantic version "major.minor.patch" string for the source
        release.
    
```
