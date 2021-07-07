# Executar o pipeline de dados do leggo-twitter pelo leggo-geral

O leggo-geral possui algumas funções que são bastante úteis também no pipeline de dados do leggo-twitter-dados.

#### Comece por aqui

Se esta for a sua primeira execução do pipeline do leggo-twitter-dados, é esperado que você já tenha levantado os containers do painel, preferencialmente pelo nosso [orquestrador de serviços](https://github.com/parlametria/leggo-geral/blob/master/compose/). Uma vez concluída esta etapa, precisamos configurar as tabelas do banco de dados do leggo-twitter-dados, explicada no passo 1 abaixo. 

> O do leggo-backend é feito pelo próprio Django no momento do levantamento do container, por isso esta etapa não é necessária para o outro banco.

### 1. Criar as tabelas
Para criar as tabelas do banco leggo-twitter-dados, basta executar o código abaixo, estando na raiz do diretório do leggo-geral:

```
./update_leggo_data.sh -setup-leggo-twitter-tables
```

Quando a execução finalizar, é possível ver o banco e as tabelas criadas entrando no diretório do [leggo-twiiter-dados](https://github.com/parlametria/leggo-twitter-dados) e digitando:

```
make feed-db-shell
```

### 2. Executar a coleta de tweets

Para executar a coleta dos tweets dos usuário que monitoramos (considerando a url de usuários do twitter, definida em [URL_USERNAMES_TWITTER](https://github.com/parlametria/leggo-geral#passo-1), basta executar:

```
./update_leggo_data.sh -process-tweets
```
Isto fará com que as tabelas `tweet_raw` e `log_update_tweets` sejam preenchidas.

### 3. Processar os tweets

Esta etapa exporta os novos tweets a serem processados, extraindo quais as proposições mencionadas, e atualizando os demais dados utilizados pelo Painel. Para isso, execute:

```
./update_leggo_data.sh -run-pipeline-twitter development
```

Uma vez concluído, os dados do leggo-twitter-dados estão prontos para serem utilizados pela API do leggo-twitter e do Painel. 
