Pessoal fiz esse tutorial baseado no orginal da microsoft pensando ao máximo facilitar para todo mundo, principalmente para quem não sabe nada de linux
Segue o link do original :  https://docs.microsoft.com/en-us/dotnet/core/install/linux-debian

**Passo 1 **
Instalar a lista de pacotes microsoft no repositorio de seu linux

wget https://packages.microsoft.com/config/debian/11/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb


**Passo 2**
Instalar a sdk  que tem o pacote dotnet6

sudo apt-get update; \
  sudo apt-get install -y apt-transport-https && \
  sudo apt-get update && \
  sudo apt-get install -y dotnet-sdk-6.0

**Passo 3**
Agora vamos atualizar a lista de pacotes do linux e em seguida fazer a instalação 
Observe que aqui já estamos instalado até o pacote aspenet core para desenvolvimento web
sudo apt-get update; \
  sudo apt-get install -y apt-transport-https && \
  sudo apt-get update && \
  sudo apt-get install -y aspnetcore-runtime-6.0

Passo 4 
Instalar de vez o pacote dotnet 6 que vem o pacote core 
sudo apt-get install -y dotnet-runtime-6.0

Pronto já era! Agora é só começar a Desenvolver!


