**Tutorial baseado no no artigo: https://www.linuxcapable.com/how-to-install-microsoft-visual-studio-code-on-debian-11/**
**Requisitos : Debian 11 ou superior**

**Passo 1 **
Entrar no terminal do windows 

**Passo 2**
Digitar Su para entrar no modo supervisor e a senha root

**Passo 3 **
Digitar apt update e enter
Digitar apt upgrade

**Passo 4**
Instalar dependências para instalação 
Esse passo se faz necessario para que apareça na lista de pacotes do linux
sudo apt install software-properties-common apt-transport-https curl -y

**Passo 5 **
Verificar se tem o pacote curl com o seguite comando
curl --version
Se acaso não tiver usar o comando 
sudo apt install curl -y

**Passo 6**
Importar chave GPG e repositório do Visual Studio
Nessa passo vamos importar para repositorio do linux a instalacao do VsCode.Segue comando:

curl -sSL https://packages.microsoft.com/keys/microsoft.asc -o microsoft.asc
gpg --no-default-keyring --keyring ./ms_signing_key_temp.gpg --import ./microsoft.asc
gpg --no-default-keyring --keyring ./ms_signing_key_temp.gpg --export > ./ms_signing_key.gpg
sudo mv ms_signing_key.gpg /etc/apt/trusted.gpg.d/


**Passo 7 **
Em segundo lugar, importe o Microsoft Visual Source Repository com o seguinte comando no seu terminal:
Com a lista de programas instalados no linux, vamos importar o repositório que tem a instalacao do vscode

echo "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main" | sudo tee /etc/apt/sources.list.d/vscode.list

**Passo 8 **
Atualizar a lista de repositorios do linux
apt update

**Passo 9 **
Instalar o Vs Code
sudo apt install code -y

**Passo 10** 
rodar pelo terminal o vscode  , digitando code ou ir pelo  menu do debiam

Pronto! Agora só usar 




