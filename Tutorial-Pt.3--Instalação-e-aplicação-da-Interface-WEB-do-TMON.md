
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

* Configurando a base de dados postgres

  * Setando a senha do usuário postgres (admin da base de dados)

    `sudo -u postgres psql`

    `ALTER USER postgres WITH PASSWORD 'sua_senha';`

    `\q`
    
    `sudo /etc/init.d/postgresql restart`

* asdfa


___
##Inicialização da interface WEB##

* *Mantenha o coletor ativo e ligado ao nó 0 (Zero), que é a sua base.*

* Para a inicialização da interface web utilize o seguinte caminho em todas as etapas: 

		 cd TMON-master/SmartSystemMonitor

,onde  `TMON-master` é a pasta raiz que você anteriormente baixou do GitHub e dscompactou

* Em seguida execute, em janelas distintas, os seguintes comandos :
	
    ` python WSNCollector.py serial@/dev/ttyUSB1:57600 0xee iris`

    `python Sensornet.py`     

    `python manage.py runserver`  

