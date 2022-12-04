# Setup DESrv step-by-step
If you think that guide in README isn't full for you, welcome to this page.

## Windows
DESrv setup process is very easy.

1. Download latest binaries on [releases page](https://github.com/Blusutils/DESrv/releases/latest) or from artifact in [Actions](https://github.com/Blusutils/DESrv/actions/workflows/dotnet.yml). DESrv builds starting from v1.2.0 is **standalone**, so you didn't need to download .NET runtime.

2. Unzip archive with binaries in any place.

3. Open your favorite terminal (cmd, powershell, Windows Terminal etc.)

4. Change current directory to with downloaded binaries using `cd` command. Like this:
```cmd
cd your/path/to/desrv
```

5. Type `des-run`.

6. DESrv cannot be started without any extensions. So, you need to find some or use our solutions like `DirectSock`.

## Linux

1. On Linux you need to install .NET Runtime or SDK version 6.0 or above:
```sh
# use way for your Linux from https://learn.microsoft.com/en-us/dotnet/core/install/linux

# on Debian-like, use following for runtime:
sudo apt-get update && \
  sudo apt-get install -y dotnet-runtime-6.0

# or for SDK
sudo apt-get update && \
  sudo apt-get install -y dotnet-sdk-6.0
```
2. Download latest DESrv binaries and unarchive them:
```sh
wget https://github.com/Blusutils/DESrv/releases/latest/download/DESrv_Linux.tar.gz
tar –xvzf DESrv_Linux.tar.gz -C ./DESrv
cd ./DESrv/outs-linux
```
3. Type `./des-run`.

4. DESrv cannot be started without any extensions. So, you need to find some or use our solutions like `DirectSock`.