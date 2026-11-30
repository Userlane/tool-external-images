# external-images
This repository hosts external images used in our K8s environments

## How images are published

CI builds `<dir>/Dockerfile` and pushes the result to
`ghcr.io/userlane/tool-external-images/<dir>:<tag>`, where `<tag>` is read from the
first `FROM` line. Each build records the Dockerfile's SHA-256 as the image label
`dev.userlane.dockerfile-sha256`, and CI rebuilds whenever the published image's
label does not match the Dockerfile in the commit. So a Dockerfile that adds layers
on top of the upstream image is republished in place when it changes, instead of
being skipped because the tag already exists.

Images published before that label existed are plain retags of upstream, so they are
left alone while their Dockerfile is only a `FROM` line, and rebuilt once it is not.

To rebuild a tag without a commit, for example to pick up newer package versions,
run the Build On Demand workflow for that directory.
