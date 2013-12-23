##Funcionalidades
####Mecanismo A - disparado em callback()
1. Armazena dados recebidos do Collector no banco de dados
1. Dispara evento de uma medida recebida

####Mecanismo B - setado via main()
1. **\*Checa atividade do nó a cada 60 segundos** - checkMotesInactive()
 1. Busca todos os motes no banco
 1. Busca status do sistema
 1. Dispara eventos de nó:
     1. Inativo, caso houver um inativo
     1. Voltou a rede, caso estava inativo
     1. Bateria baixa
     1. Nó sem amostras(exception)
1. Salva a média de temperatura entre os motes - averageSave()



##Comunicação
Se comunica através de eventos, via RabbitMQ.