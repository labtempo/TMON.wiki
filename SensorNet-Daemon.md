##Funcionalidades
####Mecanismo A - disparado em callback()
1. Armazena dados recebidos do Collector no banco de dados
2. Dispara evento de uma medida recebida

####Mecanismo B - setado via main()
1. ***Checa atividade do nó a cada 60 segundos** - checkMotesInactive()
2. Dispare evento de nó inativo


##Comunicação
Se comunica através de eventos, via RabbitMQ.