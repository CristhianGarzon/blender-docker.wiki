# Useful Docker commands
* docker save image, https://docs.docker.com/engine/reference/commandline/save/
> docker save -o /run/media/cgarzon/CRISTHIAN/gerber-mesh-image.tar cgarzon/tekt:gerber_to_mesh-2018.11.14
* docker load image, https://docs.docker.com/engine/reference/commandline/load/
> docker  load -i /run/media/cgarzon/CRISTHIAN/gerber-mesh-image.tar
* dockerimage build with arguments, https://docs.docker.com/engine/reference/commandline/build/
> docker build --build-arg ARpath=ALPHA/ -t python-blender2.79b .
* Start docker daemon service on linux
> sudo systemctl start docker
* Run docker container with bash and mounting a folder
> docker run -ti -v $HOME/Documents/TektIndustries/ar-gerber-tool/ALPHA/:/mnt -w /mnt python-blender2.79b /bin/bash
* Run docker container with GUI (http://wiki.ros.org/docker/Tutorials/GUI, tested on linux):
1. > xhost +local:root # give x server host permission to display
2. > docker run -ti --rm --name FreeCAD \
--net=host \                                                  
-e DISPLAY=unix$DISPLAY \ 
-v /tmp/.X11-unix \
-v $HOME/.Xauthority:/root/.Xauthority \
-v $HOME/freecad-workspace:/mnt \                                 
-w /mnt \
izone/freecad /bin/bash
3. > xhost -local:root # remove x server host permission to display

