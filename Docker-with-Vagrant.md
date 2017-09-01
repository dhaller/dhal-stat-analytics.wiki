
h1. *Setup*

Create 3 files

1 Vagrantfile

2 Dockerfile

3 DockerHostVagrantfile

\\


h1. *Commands* 

h2. *Within the Vagrant Host (Vagrantfile)*

vagrant up : Start Docker host VM (if not running) and starts the Docker container

* vagrant up <my-container> : name the container if more than one

vagrant global-status : Find vagrant machines status

vagrant docker-logs : See docker logs

vagrant ssh <ID from global-status>  : SSH to vagrant docker host

vagrant docker-run -t -- bash : start and execute command in container

* vagrant docker-run <my-container> -t -- bash : name the container if more than one

vagrant halt <my-container>: Stops the container, not the Docker host vm

vagrant destroy <my-container>: Destroys the Docker container

vagrant reload : Reloads all Docker containers

\\


\\


*Within the Docker Host;  (dockerhostvm)*

docker ps -a  : Show docker containers status, container ID, image ID

docker inspect -f '{{ .NetworkSettings.IPAddress }}' my-little-container  : Show Network settings

docker inspect my-little-container : Show all settings

docker attach my-little-container  : attach to a running container (may freeze)

docker exec -it my-little-container  bash : start a bash session on the container

docker history <Image ID>

\\


h2. *Within the docker container: (my-little-container)  (Dockerflle)*

ubuntu OS available

h1. *Mapping Folders*

From Host to Docker VM

{code}
DockerHostVagrantfile: config.vm.synced_folder "/Users/dhaller/talemetry_match_ec2_tools", "/host_ec2tools"
# vagrant reload <ID of Docker VM>
{code}

\\


From Host to Docker Container:

{code}
Vagrantfile:  config.vm.synced_folder "/Users/dhaller/dev", "/host_dev"
# vagrant reload
{code}

\\


From Docker VM to Docker Container:

{code}
Vagrantfile: d.volumes = ["/share_from_host/:/dock_host"]
# create the /share_from_host directory in Docker VM
# vagrant reload 
{code}

\\


h1. *Mapping Ports*

Set up an Apache webserver on port 80 in the Docker container and open it from a Host Browser.

{code}
# Vagrantfile:
 d.cmd = ["/usr/sbin/apache2ctl","-D", "FOREGROUND"]
 d.ports = ["8080:80"]
{code}

\\


From Docker Container to Docker VM:

{code}
# Vagrantfile: Port enabled for 8080
curl 127.0.0.1:8080/hello-world.html
{code}

\\


From Docker VM to Host:

{code}
# DockerHostVagrantfile
config.vm.network :private_network, ip: "10.10.10.29"
# connect on the Host
curl 10.10.10.29:8080/hello-world.html
{code}

\\


h1. *Linking Multiple Containers*

Access an Apache service between containers using a docker link between them:

1. Add a new Docker Container

* create a new Dockerfile in a new directory below the Vagrantfile directory:  ./tiny-docker/Dockerfile
{code}FROM ubuntu:14.04
RUN apt-get -qq update
RUN apt-get install -q -y curl
{code}
\\
* configure a new Docker container in the main Vagrantfile:
{code}config.vm.define "my-tiny-container" do |m|

    m.vm.provider :docker do |d|
      d.build_dir = "tiny-docker"
      d.name = 'my-tiny-container'
      d.vagrant_machine = "dockerhostvm"
      d.vagrant_vagrantfile = "./DockerHostVagrantfile"
      d.remains_running = true
      d.link("my-little-container:my-friend")
      d.cmd = ["ping", "-c 201", "127.0.0.1"]
    end
  end
{code}
\\

2. Start the new container:

{code}
vagrant up my-tiny-container
{code}

3. Access the first container (Apache server) from the new using the defined link:

{code}
vagrant docker-run my-tiny-container -t -- bash
curl my-friend/hello-world.html
{code}

\\


h1. *Sharing a Data Volume*

1. Add to Vagrantfile to configure "my-tiny-container":

{code}
d.create_args = ["--volumes-from=my-little-container"]	
{code}

2. Volumes will be accessible from "my-tiny-container"

{code}
vagrant docker-run my-tiny-container -t -- bash
{code}

\\


h1. *Sharing a Data Container*

Volumes are directories or files that exist outside the container, mapped to /data in the container, and a private directory in the Docker VM.

This data will be stored as long as a reference remains. Docker volumes, and the data they contain, {_}survive as long as any container references them_, even indirectly, as long as the data container exists (even if not running)

1. Create a data container in the Vagrantfile:

{code}
  config.vm.define "my-data-container" do |m|
    m.vm.provider :docker do |d|
      d.build_dir = "data-docker"
      d.name = 'my-data-container'
      d.vagrant_machine = "dockerhostvm"
      d.vagrant_vagrantfile = "./DockerHostVagrantfile"
      d.remains_running = true
    end
  end
{code}

2. Dockerfile

{code}
FROM ubuntu:14.04
VOLUME /data
{code}

\\


\\