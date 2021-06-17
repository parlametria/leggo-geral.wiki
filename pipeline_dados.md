## Execução do pipeline de dados

O arquivo responsável pela execução do pipeline dos dados é o `update_leggo_data.sh`, um script shell que realiza o build dos containers necessários e realiza a chamada de cada um, dependendo do argumento passado na chamada deste script.

- Utiliza o crontab para executar tarefas automaticamente;
- Gera um log com o resultado do processamento dos dados.

### Arquitetura

A seguir é possível visualizar a arquitetura do leggo-geral usando os diagramas de contexto e de containers do modelo C4.

**1. Diagrama de contexto**

![](https://github.com/parlametria/leggo-geral/blob/master/wiki/images/1_diagrama_de_contexto.png)


**2. Diagrama de containers**

![](https://github.com/parlametria/leggo-geral/blob/master/wiki/images/2_diagrama_de_container_pipeline.png)