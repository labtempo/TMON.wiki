#### _Recapitulando ..._ ####

#####Instalar algum programa nos sensores:#####

* Pegar porta USB: 


`sudo chown <usuario>:<grupo> /dev/ttyUSB* `

* Acessar a pasta onde está o programa desejado.
	
	 ( Ex.:cd  /opt/tinyos-2.1.2/apps/Blink/ )

* Usar o comando : 

 *   `make iris install,0 mib520,/dev/ttyUSB0`   , onde:

     *    iris corresponde a placa onde o sensor irá rodar;

     *  0 seria o referencial da placa;
		*             Por convenção do laboratório,para maior facilidade de reconhecimento e organização, normalmente definiremos de 0-9 como o coletor na base , múltiplos de 10 os transmissores e outros valores como os sensores.
	*         Mib520 , é o tipo de base;
	*         USB**0** , onde 0 - entrada e  1 -  saída .

_______

##Instalar aplicação embarcada do TMON no sensor##

* Copiar o arquivo

>	/opt/tinyos-2.1.2/tos/sensorboards/mda100/cb/TempImplP.nc 

para 

>	/opt/tinyos-2.1.2/tos/sensorboards/mda100/

* Baixar o arquivo TMON-master.zip do repositório do TMON no Github e descompactá-lo em alguma pasta.

* Entrar na pasta 


> TMON-master/EmbeddedTMON/trunk/src 

e executar o comando 

`make iris install,0 mib520,/dev/ttyUSB0`. 

