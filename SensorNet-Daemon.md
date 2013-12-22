##Funcionalidades
####Mecanismo A
1. Armazena dados recebidos do Collector no banco de dados
2. Dispara evento de uma medida recebida

####Mecanismo B
1. **Checa atividade do nó(checkMotesInactive()) a cada 60 segundos**
2. Dispare evento de nó inativo


##Comunicação
Se comunica através de eventos, via RabbitMQ.