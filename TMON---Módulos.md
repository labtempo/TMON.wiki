# Módulos

## Camada de Aplicação
### Collector
O Collector(coletor) tem a finalidade de receber e enviar para o armazenamento os dados oriundos de captura dos sensores. 

### SensorNet
É o módulo responsável por fazer a interface com a rede sem fio dentro da aplicação. É o módulo o qual recebe os dados do coletor(agente externo) e armazena-os no banco de dados. O SensorNet também é o responsável por conhecer o status da RSSF.

## Camada de persistência
Camada responsável pelo armazenamento dos dados. Mantém dados no banco de dados

## Camada de apresentação
Camada responsável pela apresentação de dados para o usuário

## Barramento
O barramento para a comunicação entre os módulos utilizado atualmente é baseado em eventos, funcionando com um servidor publish-subscribe RabbitMQ.