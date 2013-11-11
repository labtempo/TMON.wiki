# Módulos

## Camada de Aplicação
### Collector
O Collector(coletor) tem a finalidade de receber e enviar para o armazenamento os dados oriundos de captura dos sensores. 

### SensorNet
É o módulo responsável por monitorar o status da RSSF. Previsor simples, baseado na média de consumo da bateria em função de tempo, é empregado para estimar a duração bateria.

## Camada de persistência
Camada responsável pelo armazenamento dos dados. Mantém dados no banco de dados

## Camada de apresentação
Camada responsável pela apresentação de dados para o usuário

## Barramento
O barramento para a comunicação entre os módulos utilizado atualmente é baseado em eventos, funcionando com um servidor publish-subscribe RabbitMQ.