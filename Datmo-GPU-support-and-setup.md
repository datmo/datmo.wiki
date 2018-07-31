Datmo allows GPU tasks to be ran IF you have nvidia-docker-2 installed.

Here's a quick guide using an AWS Community AMI as the starting point.

1. (a) Start by launching a new machine from this image. `Deep Learning AMI (Ubuntu) Version 9.0 (ami-33f9e753)`
       - Select a g2 server.   `g2.2xlarge` was used for this tutorial

    (or)

   (b) For ubuntu 16.04, follow the steps in this blog, to setup CUDA version 9.0, https://yangcha.github.io/CUDA90/


2. Install [docker-ce](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-using-the-repository) as follows,

* For some reason `dpkq` lock files exist when you first start this AMI. These files prevent you from installing new packages.  Deleted them. 
```bash
sudo rm /var/cache/apt/archives/lock
sudo rm /var/lib/dpkg/lock
sudo rm /var/lib/apt/lists/lock
# Now you can follow the steps from docker-ce install
```

```
sudo apt-get install     apt-transport-https     ca-certificates     curl     software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository    "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

sudo apt-get update

sudo apt-get install docker-ce

# Test if docker is working
sudo docker run hello-world

# To remove the requirement of using `sudo` for all docker commands, assign the current use to the docker group
sudo usermod -aG docker $USER

# Logout for changes to take effect.
exit

```
3. Install [Nvidia Docker 2](https://github.com/NVIDIA/nvidia-docker/wiki/Installation-(version-2.0)) as follows,
```
# Add repos from  https://nvidia.github.io/nvidia-docker/
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | \
  sudo apt-key add -
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | \
  sudo tee /etc/apt/sources.list.d/nvidia-docker.list
sudo apt-get update

# Install Nvidia Docker 2
sudo apt-get install nvidia-docker2
sudo pkill -SIGHUP dockerd


# Confirm nvidia runtime
docker info | grep Runtimes
Runtimes: nvidia runc

# Run test image to confirm 
docker run --runtime=nvidia --rm nvidia/cuda nvidia-smi

Wed May 16 21:53:23 2018       
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 384.111                Driver Version: 384.111                   |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  GRID K520           On   | 00000000:00:03.0 Off |                  N/A |
| N/A   38C    P8    17W / 125W |      1MiB /  4036MiB |      0%      Default |
+-------------------------------+----------------------+----------------------+
                                                                               
+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID   Type   Process name                             Usage      |
|=============================================================================|
|  No running processes found                                                 |
+-----------------------------------------------------------------------------+

```



