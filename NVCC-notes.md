# Switch CUDA Versions
I have done most of my testing in `CUDA 11.7`, as its what the original authors use, but have run into issues as `CUDA 12.4` is the default one installed on my system by `nvidia-container-toolkit`. So, how can we use multiple CUDA versions at once? The following scripts are for WSL Ubuntu 24.04, but there is similar ones for other Linux distros.

## Installing CUDA 11.7
If you follow the instructions on the nvidia container toolkit page, it will instead have the last line as `sudo apt-get -y install cuda`, which despite the previous commands will install the newest version
```shell
wget https://developer.download.nvidia.com/compute/cuda/repos/wsl-ubuntu/x86_64/cuda-wsl-ubuntu.pin
sudo mv cuda-wsl-ubuntu.pin /etc/apt/preferences.d/cuda-repository-pin-600
wget https://developer.download.nvidia.com/compute/cuda/11.7.1/local_installers/cuda-repo-wsl-ubuntu-11-7-local_11.7.1-1_amd64.deb
sudo dpkg -i cuda-repo-wsl-ubuntu-11-7-local_11.7.1-1_amd64.deb
sudo cp /var/cuda-repo-wsl-ubuntu-11-7-local/cuda-*-keyring.gpg /usr/share/keyrings/
sudo apt-get update
sudo apt-get -y install cuda-11-7
```

### Swapping between cuda versions
Its not convenient to manually switch, so here are some example shell scripts to easily swap between cuda versions. Note that the top shebang must be switched to the path of whatever shell you use. Additionally, you must choose the relevant cuda versions for yourself. I have put these files in my `~/` directory so they are easily accessible. For Ubuntu, cuda versions should be installed in `/usr/local/`

#### Cuda 11.7
```sh
#File : use_cuda_11.7.sh
#!/usr/bin/env zsh

export CUDA_HOME=/usr/local/cuda-11.7
path=($CUDA_HOME/bin $path)
export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH

echo "Switched to CUDA 11.7"
echo "CUDA_HOME is now set to $CUDA_HOME"
echo "Please run 'source ~/use_cuda_11.7.zsh' to apply these changes to your current shell session."n
```
#### Cuda 12.4
```sh
#File: use_cuda_12.4.sh
#!/usr/bin/env zsh

export CUDA_HOME=/usr/local/cuda-12.4
path=($CUDA_HOME/bin $path)
export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH

echo "Switched to CUDA 12.4"
echo "CUDA_HOME is now set to $CUDA_HOME"
echo "Please run 'source ~/use_cuda_12.4.zsh' to apply these changes to your current shell session."t
```

Once applied, run `nvcc --version` to check which you are running. 


# My Environment
I am running
- Ubuntu 22.04 WSL
- CUDA 11.7.1/12.4 (cudatoolkit for linux to get nvcc) ([version archive](https://developer.nvidia.com/cuda-toolkit-archive))