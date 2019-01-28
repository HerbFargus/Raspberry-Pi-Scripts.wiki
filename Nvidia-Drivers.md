On Ubuntu 18.04: Linux Mint 19.1

- Disable Secure Boot
- Install Nvidia Repository
- Update Drivers/CUDA
- Install Python/Pytorch
- Install ESRGAN

Nvidia Repository:

```
$ sudo add-apt-repository ppa:graphics-drivers/ppa
$ sudo apt update
```

Check Recommended Drivers:
```
$ ubuntu-drivers devices
```

Install Drivers:

```
$ sudo ubuntu-drivers autoinstall
```

or 

```
$ sudo ubuntu-drivers nvidia-415
```

Disable MOK Secure Boot:

```
sudo apt-get install mokutil
sudo mokutil --disable-validation
```

Install CUDA tools:

```
sudo apt-get install nvidia-cuda-toolkit
```

reboot

Verify nvidia is running

```
nvidia-smi
```

Install Python 3:

Anaconda is a simple way o do it: https://www.anaconda.com/download/#linux

```
bash Anaconda3-2018.12-Linux-x86_64.sh
```

Install Pytorch:

