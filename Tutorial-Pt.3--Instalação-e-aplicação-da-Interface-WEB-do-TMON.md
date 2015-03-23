
##Instalação voltada à interface WEB


* Instalar o postgres com o comando 

  `sudo apt-get install postgresql`


* Instalar o servidor de eventos:

  `sudo apt-get install rabbitmq-server`


* Instalar a API de interação em python com o servidor de eventos: 

  `sudo apt-get install python-pika`

* Istalar o django com o comando

   `sudo apt-get install python-django`

* Bibliotecas necessárias  para plotagem do grafo:

      `sudo apt-get install libgv-python`

      `sudo apt-get install graphviz-dev` 

      `sudo apt-get install python-pip`

      `sudo apt-get install python-matplotlib`

      `sudo easy_install networkx`

      `sudo easy_install pygraphviz`

* Bibliotecas necessárias para conexão na base de dados:
  
    `sudo apt-get install libpq-dev`

      
    `sudo easy_install psycopg2`

* Ferramenta para administrar a base de dados

    `sudo apt-get install pgadmin3`

    #### Configurando a base de dados postgres:

   * Setando a senha do usuário postgres (admin da base de dados). **[Faça esse passo 2 vezes]**

    `sudo -u postgres psql`

    `ALTER USER postgres WITH PASSWORD 'sua_senha';`

    `\q`
    
    `sudo /etc/init.d/postgresql restart`

    #### Conectando o banco de dados:

* Abra o PgAdmin:

* Conectar

     > Nome:    SmartSystemMonitor

     > Host:    (selecione aqui o IP para o seu Host, sendo 127.0.0.1 o localhost)

     > e coloque a sua senha escolhida anteriormente.

após isso, copiar o conteudo do arquivo `Banco de Dados.txt` (localizado em /TMON-master/) nos database de *postgres* e *SmartSystemMonitor*. Para tal, no PgAdmin, ao clicar sobre um dos referidos database com o botão direito do mouse, selecione `CREATE script.` 

* Na pasta `\TMON-master\SmarSystemMonitor\` é preciso realizar algumas alterações em alguns arquivos:

    * Em  `settings.py` , altere o PASSWORD e o HOST para os definidos como os do seu banco de dados;

    * Em  `Shared.py` , altere o EVENT_SERVER para o seu host previamente definido.



------


####Instalação do Virtual Env:

* Afim de manter o funcionamento da interface web, invariavelmente da versão do django, instalaremos o virtual env:
    
    >    sudo apt-get install mercurial python-dev python-numpy \
    >    libsdl-image1.2-dev libsdl-mixer1.2-dev libsdl-ttf2.0-dev libsmpeg-dev \
    >    libsdl1.2-dev  libportmidi-dev libswscale-dev libavformat-dev libavcodec-dev


   adicionaremos ainda os seguintes pacotes,


  `sudo apt-get install libgv-python`
    
  `sudo apt-get install libfreetype6-dev`

  `sudo apt-get install python-pip`

  `sudo apt-get install python-virtualenv`
    

* Instalado virtual env, partimos para a criação do ambiente propriamente dito:
 
  `$ virtualenv env`

  `$ source ./env/bin/activate`

    * O primeiro comando irá criar o ambiente virtual na pasta "env" e o segundo irá executar esse ambiente, você deverá ver um __(env) $__ no prompt de comando, o que significa que vc está dentro do ambiente virtual. Para sair do ambiente virtual use:

  ` $ deactivate`

* Os passos a seguir devem ser executados dentro do virtual env, por isso se não estiver dentro do virtualenv inicie com o comando:

  `$ source ./env/bin/activate`

* A partir deste momento podemos instalar os módulos python que desejamos dentre deste ambiente:

  `(env)$ pip install Django==1.3`

  `(env)$ pip install django-bootstrap-toolkit`

  `(env)$ easy_install pil`

  `(env)$ pip install pika`

  `(env)$ pip install numpy`

  `(env)$ pip install networkx`

  `(env)$ pip install pygraphviz`

  `(env)$ pip install PySDL2`

  `(env)$ pip install pyserial`

  `(env)$ pip install psycopg2`

  `(env)$ pip install pypq`

  `(env)$ pip install matplotlib`

  `(env)$ easy_install python-graph-core`

  `(env)$ easy_install python-graph-dot`

  
* Instalação do pygame:

  `(env)$ pip install hg+http://bitbucket.org/pygame/pygame`
  
  
-----

* Digite o comando

  `sudo gedit ~/.bashrc`

e substitua

   >  export PYTHONPATH=$TOSROOT/support/sdk/python:$PYTHONPATH

por

   >  export PYTHONPATH=$TOSROOT/support/sdk/python:/<*endereço até a pasta TMON-master*>/TMON-master/SharedLibs/trunk/src:/<*endereço até a sua virtualenv*>/env/lib/python2.7/site-packages:$PYTHONPATH

Preste atenção nos endereços adicionados ao PYTHONPATH

* Dê o comando para carregar as alterações

  `source ~/.bashrc`

___
##Inicialização da interface WEB##

* *Mantenha o coletor ativo e ligado ao nó 0 (Zero), que é a sua base.*

* Para a inicialização da interface web utilize o seguinte caminho em todas as etapas: 

  `$ virtualenv env`

  `$ source ./env/bin/activate`

  `(env)$ cd TMON-master/SmartSystemMonitor`

,onde  **TMON-master** é a pasta raiz que você anteriormente baixou do GitHub e dscompactou

* Em seguida execute, em janelas distintas, os seguintes comandos :
	
    `(env)$  python WSNCollector.py serial@/dev/ttyUSB1:57600 0xee iris`

    `(env)$ python Sensornet.py`     

    `(env)$ python manage.py runserver`  
