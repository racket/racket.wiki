Racket docker packages

https://hub.docker.com/r/racket/racket/

More details at

https://github.com/jackfirth/racket-docker

----

Docker error? 

`Gtk initialization failed for display ":0"`

The container must be run with the following environmental variables set ...
`docker run -it --rm -e DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix -v /home/phage/projects:/home/phage/projects --hostname rack8 --name rack8 rack8:base`

Note: flag `-e DISPLAY`
