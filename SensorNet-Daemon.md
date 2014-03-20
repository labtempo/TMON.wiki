##Funcionalidades
####Mecanismo A - disparado em `callback()`
1. Armazena dados recebidos do [Collector](Collector) no banco de dados
1. Dispara evento de uma medida recebida

####Mecanismo B - setado via `main()`
1. **\*Checa atividade do nó a cada 60 segundos** - `checkMotesInactive()`
 1. Busca todos os motes no banco
 1. Busca status do sistema
 1. Dispara eventos de nó:
     1. Inativo, caso houver um inativo
     1. Voltou a rede, caso estava inativo
     1. Bateria baixa
     1. Nó sem amostras(exception)
1. Salva a média de temperatura entre os motes - `averageSave()`

##Persistência
O SensorNet tem acesso ao banco de dados através dos seguintes modelos:

1. Sample
1. Mote
1. SystemStatus
1. AverageTemperature

Os modelos estão em `SensornetMonitor.models`

##Comunicação
Se comunica através de eventos, via RabbitMQ.

####Entrada
**Exchage**: _readings_

**Tipo**: _fanout_

**Exclusivo**: _sim_

**Função de processamento**: `callback()`

####Saída
**Exchage**: *mote_status*

**Tipo**: _fanout_

**Routing Key**: _''_

Publicações realizadas pela função `publish()` do `Shared.py`

##Observações
1. Nós roteadores são múltiplos de 10