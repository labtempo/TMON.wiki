##Funcionalidades
####Mecanismo A - disparado em callback()
1. Armazena dados recebidos do Collector no banco de dados
2. Dispara evento de uma medida recebida

####Mecanismo B - setado via main()
1. **\*Checa atividade do nó a cada 60 segundos** - checkMotesInactive()
 1. Checa os motes no banco
 2. checa status do sistema
 3. Dispara evento de nó:
   a. inativo, caso houver um inativo
   b. voltou a rede
   c. bateria baixa
3. Salva a média de temperatura entre os motes - averageSave()



##Comunicação
Se comunica através de eventos, via RabbitMQ.