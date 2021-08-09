These steps are valid for a Linux system (Ubuntu)

## Update the OS system

``` apt-get update ```
``` apt_get upgrade -y ```

## Ruby Installation
``` apt-get install ruby -y ```

## python Installation
``` apt-get install python3.6 -y ```
``` apt install python3-pip -y ```
``` pip3 install pandas ```
``` pip3 install numpy ```
``` pip3 install scipy ```

## OpenMPI installation
``` apt-get install build-essential ```
``` cd ${code_path}/packages
``` tar -zxf openmpi-1.10.2.tar.gz ```
``` cd openmpi-1.10.2 ```
``` ./configure --prefix=/home/opt/openmpi ```
``` make ```
``` make install ```

## 

 