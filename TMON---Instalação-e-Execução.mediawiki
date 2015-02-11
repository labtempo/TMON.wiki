Antes de Rodar a aplicação baixe o rabbitmq, o django e o postgres(fazendo o backup do banco de dados deste).

#
##Passos para instalação do ambiente TinyOs
:
* Adicionar a fonte de repositórios 
   deb http://tinyos.stanford.edu/tinyos/dists/ubuntu natty main
   deb http://tinyos.stanford.edu/tinyos/dists/ubuntu lucid main
   deb http://tinyos.stanford.edu/tinyos/dists/ubuntu maverick main
no arquivo  de fontes /etc/apt/sources.list
* Atualizar as listas do repositório sudo apt-get update
* Instalar os pacotes de compilação essenciais sudo apt-get install build-essential autoconf
* Instalar os pacotes de compilação essenciais do python sudo apt-get install python-dev
* Instalar o tinyos-2.1.2 digitando o comando sudo apt-get install tinyos-2.1.2
* Instalar o Subversion digitando sudo apt-get install subversion
* Altere as variáveis de ambiente. Abra o arquivo pelo comando sudo gedit ~/.bashrc, e adicione as seguintes linhas:  

     export TOSROOT=/opt/tinyos-2.1.2
     export TOSDIR=$TOSROOT/tos
     export CLASSPATH=$TOSROOT/support/sdk/java/tinyos.jar:.$CLASSPATH
     export MAKERULES=$TOSROOT/support/make/Makerules
     export PYTHONPATH=$TOSROOT/support/sdk/python:$PYTHONPATH

* Dê o comando para carregar as alterações
  `$source ~/.bashrc`
* Altere as permissões de acesso ao diretório do TinyOs digitando o comando: sudo chown -R <usuario:usuario> /opt/tinyos-2.1.2
* Vá ao diretório pelo comando cd /opt/tinyos-2.1.2/tos/lib/tosboot e compile o tosboot para o iris digitando make iris e para o micaz digitando make micaz
* Teste também o tossim: no diretório /opt/tinyos-2.1.2/apps/Blink/ execute make iris sim e make micaz sim.


##Instalação do deluge
:
* Agora baixe os fontes do repositório em uma página qualquer com o comando: svn checkout http://tinyos-main.googlecode.com/svn/trunk/ tinyos-main-read-only
* Copie o diretório tools que foi baixado na pasta do repositório para a pasta raiz do TinyOS: /opt/tinyos-2.1.2/
* Agora vá ao diretório tools pelo comando  cd $TOSROOT/tools e digite ./Bootstrap e depois ./configure
* Agora vá ao diretório cd $TOSROOT/tools/tinyos/misc e digite make e depois sudo make install


#Instalar algum programa nos sensores:
:
* Acessar a pasta onde está o programa desejado. ( Ex.:cd  /opt/tinyos-2.1.2/apps/Blink/ )
* Usar o comando : 
**  make iris install,0 mib520,/dev/ttyUSB0   , onde:
***         iris corresponde a placa onde o sensor irá rodar;
***         0 são os sensores;
****             Por convenção, normalmente definiremos 0 como o coletor na base , múltiplos de 10 os roteadores e outros valores como os sensores em si.
***         Mib520 , é o tipo de base;
***         USB0
****               , onde 0 - entrada e  1 -  saída .


#Rodar TMON
Coletor ligado ao nó 0 (Zero)
Caminho: 
~/workspace/Thermal_Management/SmartSystemMonitor

Comando:
$ python WSNCollector.py serial@/dev/ttyUSB1:57600 0xee iris

Sensornet 
Iniciando Sensornet, diretório: ~/workspace/Thermal_Management/SmartSystemMonitor
Comando:
$python Sensornet.py

Rodando Servidor 
$python manage.py runserver
