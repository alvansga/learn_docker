# History log
===========
```
  500  sudo apt update
  501  sudo apt install     ca-certificates     curl     gnupg     lsb-release
  502  sudo install -m 0755 -d /etc/apt/keyrings
  503  ls -ld /etc/apt/keyrings
  504  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
  505  cat /etc/apt/keyrings
  506  cat /etc/apt/keyrings/docker.gpg
  507  sudo chmod a+r /etc/apt/keyrings/docker.gpg
  508  ls -l /etc/apt/keyrings/docker.gpg
  509  echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  510  https://download.docker.com/linux/ubuntu \
  511  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
  512  cat /etc/apt/sources.list.d/docker.list
  513  sudo apt update
  514  apt policy docker-ce
  515  sudo apt install -y     docker-ce     docker-ce-cli     containerd.io     docker-buildx-plugin     docker-compose-plugin
  516  ping 8.8.8.8
  517  sudo apt install -y     docker-ce     docker-ce-cli     containerd.io     docker-buildx-plugin     docker-compose-plugin
  518  sudo systemctl status docker
  519  docker --version
  520  docker version
  521  sudo docker run hello-world
  522  docker run hell-world
  523  sudo docker run hello-world
  524  groups
  525  sudo usermod -aG docker $USER
  526  groups
  527  exit
  528  ss -tlnp | grep 5216
  529  LISTEN 0      512         127.0.0.1:5216      0.0.0.0:*    users:(("hello_world",pid=3048,fd=199))
  530  LISTEN 0      512             [::1]:5216         [::]:*    users:(("hello_world",pid=3048,fd=200))
  531  curl http://localhost:5216
  532  ps aux | grep dotnet
  533  cd ../../../d/DOTNET/dotnet_projects/hello_world/
  534  ls
  535  cat Pro
  536  cat Program.cs
  537  curl http://localhost:5216/weatherforecast
  538  git status
  539  git add .
  540  git commit -m "add root simple hello world"
  541  dotnet publish -c Release -o /app/publish
  542  ls
  543  dotnet publish -c Release -o ./app/publish
  544  ls
  545  cd app/publish/
  546  ls
  547  cd ../..
  548  nano Dockerfile
  549  docker build -t hello_aspdotnet .
  550  ls
  551  rm Dockerfile
  552  nano Dockerfile
  553  docker build -t hello_aspdotnet .
  554  ls
  555  git status
  556  cd app/publish/
  557  ls
  558  docker images
  559  docker run -d --name hello_asp hello_aspdotnet
  560  docker ps
  561  docker logs hello_asp
  562  curl http://localhost:8080/weatherforecast
  563  docker ps
  564  docker stop hello_asp
  565  docker rm hello_Asp
  566  docker rm hello_asp
  567  docker ps -a
  568  docker run -d --name hello_asp -p 8080:8080 hello_aspdotnet
  569  docker ps

//modifikasi backend software, lalu build image docker ulang, stop dan remove container, create container ulang dgn docker run

  650  docker build -t hello_aspdotnet_image .
  651  docker ps
  652  docker stop hello_asp; docker rm hello_asp
  653  docker run -d --name hello_asp -p 8080:8080 hello_aspdotnet_image
  654  docker logs hello_asp
  655  history | grep -n 20
  656  history | tail -n 20
```

## how to install dotnet in wsl2 from tar.gz

```
wget https://builds.dotnet.microsoft.com/dotnet/Sdk/10.0.100/dotnet-sdk-10.0.100-linux-x64.tar.gz
mkdir -p $HOME/.dotnet
tar -xzf dotnet-sdk-10.0.100-linux-x64.tar.gz -C $HOME/.dotnet
nano ~/.bashrc
```

tambahkan code ini ke .bashrc
```
export DOTNET_ROOT=$HOME/.dotnet
export PATH=$PATH:$HOME/.dotnet
```

jalankan
```
source ~/.bashrc
dotnet --version
```
