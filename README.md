# external-images
This repository hosts external images used in our K8s environments

## How images are published

CI builds `<dir>/Dockerfile` and pushes the result to
`ghcr.io/userlane/tool-external-images/<dir>:<tag>`, where `<tag>` is read from the
first `FROM` line. A push rebuilds an image when it edits that Dockerfile, and
otherwise only when the tag is missing from the registry. So a Dockerfile that adds
layers on top of the upstream image is republished in place when it changes, instead
of being skipped because the tag already exists.

To rebuild a tag without a commit, for example to pick up newer package versions,
run the Build On Demand workflow for that directory.
