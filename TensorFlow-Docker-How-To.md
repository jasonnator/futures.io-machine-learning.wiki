# Run TensorFlow Within Docker

This is a write up on how to run the latest TensorFlow 2.0 in a Docker container.  I went off of several documentation pages but mostly, [TensorFlow Docker].

## Requirements

 - TensorFlow 2.0
	 - `docker pull tensorflow/tensorflow:2.0.0b1-py3`
 - Python 3

## Assumptions

 - A super clean, OS agnostic environment that everyone can use.
 - Once inside the Docker container, Python 3 will be used.
 - No apt-get or pip install scripts running automatically.
	 - We can change this if there is a consensus on items which are necessary (vim perhaps)
 - No ports are mapped between host and container.
 - A single host directory will be mounted to the Docker container.

## Obtain TensorFlow

`docker pull tensorflow/tensorflow:2.0.0b1-py3`
There were numerous builds available which are delineated by tags.  Take a look at [dockerHub].  The format is `pull <repo>/<image>:<tag>`  I chose `2.0.0b1-py3` for this proof of concept.

## Running TensorFlow

I used the following command in Windows Powershell (I wouldn't recommend Windows cmd) which I'll break down piece by -piece:
`docker run -it --rm --name mountTest --mount type=bind,source=C:\testMount,target=/testDir tensorflow/tensorflow:2.0.0b1-py3`

 - `docker run` self explanatory, just make sure you have docker installed.
 - `-it` Interactive mode.  If you don's use this, you can `docker attach <image_name>` to get in the docker environment later.
 - `--rm` this flag sets the container to automatically remove itself once it is exited.  You can also run `docker container rm <containerName>` later if this is omitted.
 - `--name mountTest` Human readable name instead of a hash id.
 - `--mount type=bind` This is by far the most error prone portion of the command. `source` and `target` are self explanatory.  I initially tried using the default `tmp` folder in the docker image but never could get it to work.  Instead, I create an additional directory, `testDir` which worked right out of the box.  For simplicity on the host, I `testMount` placed on the `C:\` but wouldn't recommend that for anything other than convenience while testing.
 - `tensorflow/tensorflow:2.0.0b1-py3` this is the docker <image>:<tag>.  There are numerous others available at [dockerHub].  Also, the beta 2.0 versions are typically on page 2.

## Mounting a Host Directory

I did quite a bit of testing and there are many good things when it comes to mounting a directory in the host OS:
 - host to container, container will have all host files
 - container to host, any changes in the container will be reflected in the host directory

[dockerHub]: https://hub.docker.com/r/tensorflow/tensorflow/tags?page=1
[TensorFlow Docker]: https://www.TensorFlow.org/install/docker