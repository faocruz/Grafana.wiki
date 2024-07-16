# >>Configuração de rede Oracle VM VirtualBox

Ativando placa de rede modo Bridge

![foto1](https://github.com/user-attachments/assets/52a37f0b-deb8-4a91-b622-ac5fcdcb8651)

Debian VERSION="12 (bookworm) instalado.

>>Instalando Grafana (Comandos)
 
#Atualizando pacotes:

apt-get update
apt-get upgrade

# >>Instalando pacotes

sudo apt-get install -y apt-transport-https software-properties-common wget

#Importando a chave GPG:

sudo mkdir -p /etc/apt/keyrings/
wget -q -O - https://apt.grafana.com/gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null

#Repositório:

echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list

#Atualizando pacotes

apt-get update

#Instalando o Grafana
apt-get install grafana-enterprise


![image](https://github.com/user-attachments/assets/3682ff54-9b9e-45cc-beb6-ab924b3ccf31)
