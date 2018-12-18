```text
NAME
    gh-repo-log - Read/write logs in the "didactic management repo"

SYNOPSIS
    gh-repo-log --read [--project=<project>] [--deploy-env=<deploy_env>]
                [--type=approved|deployed]
                [--image-tag=<image_tag>|--source_version=<src_vers>]
    gh-repo-log --write [--project=<project>] --deploy-env=<deploy_env>
                     --type=approved|deployed --image-tag=<image_tag>
                     [<details>]
    gh-repo-log -h|--help

DESCRIPTION
    This script implements the "authorization and deployment logging"
    component of the didactic framework using a separate GitHub repo
    ("didactic-mgr"). Logs are simple text files with structured messages
    stored in the master branch of the repo.
    
    Every log message is associated with a project (target repo), an image tag,
    a type, and a deployment environment. The start of every log entry has a
    distinct format that allows the logs to be searched unambiguously.
    
    The following arguments are currently supported:
    
    --read
        Read a log. Selected log entries are written to standard output.
    
    --write
        Write an entry to a log.
    
    --image-tag=<image_tag>
        When writing, the image tag to include in the message (required). When
        reading, only log entries with a matching image tag are shown
        (optional). An image tag has the form
            <source_version>-<timestamp><image_qualifier>, where
        <source_version> is the "major.minor.patch" part of the release tag,
        <timestamp> is the UTC creation time of a specific image, and
        <image_qualifier> is the metadata portion of the release tag, with
        "+" replaced by "-".
    
    --source-version=<src_vers>
        When reading, only log entries with a matching source version in their
        image tag are shown (optional). This cannot be used in --write mode, or
        when --image-tag is included.
    
    --project=<project>
        The project (GitHub repo) that is the subject of the log entry. If not
        set, ${CIRCLE_PROJECT_REPONAME}/${CIRCLE_PROJECT_REPONAME} is used.
    
    --type=approved|deployed
        The approval type. This is required when writing. When reading, this
        is optional, and indicates that only log entries with a matching type
        are wanted.
    
    -h|--help
        Print this help text and exit.

    <details>
        When writing, arbitrary text that will be appended to the log message.
    
ENVIRONMENT
    CIRCLE_PROJECT_USERNAME
        The git project username.
    
    CIRCLE_PROJECT_REPONAME
        The git project reponame.
    
    DEPLOY_ENV
        The deployment environment to use if the --deploy-env argument is not
        provided.
    
    IMAGE_TAG
        The image tag to use if the --image-tag argument is not provided.
    
```
