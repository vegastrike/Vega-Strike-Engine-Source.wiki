## General
Vega Strike has facilities to build docker containers for our build system in the repo build-system-docker-images. This allows us to download a docker image, load the relevant branch on it, build and run unit tests in a fairly automated way. As a result, we can make minor modifications to the code and see the effect without running the whole CICD process, which is quite lengthy.

## Steps
### Clone Repo
As it says. Clone https://github.com/vegastrike/build-system-docker-images.

### Download yq
The repo relies on yq, a command line parser of json, xml and yaml. On a recent system, I ran _sudo snap install yq_ successfully.
When I switched to mint, snap was no longer available. Getting the latest from github is pretty simple.

`wget https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64`<br/>
`sudo mv yq_linux_amd64 /usr/bin/yq`<br/>
`sudo chmod +x /usr/bin/yq`<br/>

### Download the image
Go to _/build-system-docker-images/tools_.
Run _./vs-image.sh show-images_. It should show no available images on the system.<br/>
Run _./vs-image.sh show-ci-images_. It should show available images for download.<br/>
Run _./vs-image.sh --image-base \<ci-image\> build-base_ to download it.<br/>
Run _./vs-image.sh show-images_ again. It should show the downloaded image on the system.

### Build the image
Run _./vs-image.sh --git-branch \<failing branch> --image-base \<base image> build_.

Note: the base image name here is the one from _show-images_ can be subtly different from the _show-ci-images_ name. For me, it was _ubuntu:noble_ and _ubuntu_noble_.

### Run the CICD
Run _./vs-image.sh  --image-base ubuntu_noble run_.

### Modify the offending file
_docker cp <docker name e.g. jolly_joe>:/home/vegastrike/Vega-Strike-Engine-Source/engine/src/dummy.cpp dummy.cpp_

Edit the file.

_docker cp <docker name e.g. dummy.cpp jolly_joe>:/home/vegastrike/Vega-Strike-Engine-Source/engine/src/dummy.cpp_

### Rebuild
In the _engine_ folder, run _/usr/bin/cmake ._

Build the project by running _/usr/bin/cmake --build ._

Run the test _/usr/bin/ctest -C Debug -T test --output-on-failure -R ^\<File\>\.\<Test\>$_

## Issues
There should be an option to mount the docker drive, so people can open files using an IDE.