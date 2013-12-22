##Funcionalidades
####Mecanismo A - disparado em callback()
1. Armazena dados recebidos do Collector no banco de dados
1. Dispara evento de uma medida recebida

####Mecanismo B - setado via main()
1. **\*Checa atividade do nó a cada 60 segundos** - checkMotesInactive()
 1. Busca todos os motes no banco
 2. Busca status do sistema
 3. Dispara evento de nó:
     1. Inativo, caso houver um inativo
     2. Voltou a rede, caso estava inativo
     3. Bateria baixa
2. Salva a média de temperatura entre os motes - averageSave()



##Comunicação
Se comunica através de eventos, via RabbitMQ.