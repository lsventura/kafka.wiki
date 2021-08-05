## Container Kafka

Para criação do container Kafka é necessário seguir os passos abaixo:
1. Dentro do explorer, procurar o caminho \\wsl$
2. Entrar na pasta Ubuntu/home/'user'/ e criar uma pasta chamada kafka
3. Salvar o arquivo "docker-compose-kafka.yml" dentro da pasta kafka criada no passo 2 e renomear para `docker-compose.yml`
4. Iniciar o terminal Ubuntu e ir até o diretório criado: `cd kafka/`
5. Para o Docker baixar as imagens e iniciar a instalação dos containers Kafka, é necessário digitar o comando: `docker compose up -d`
6. Após o passo 5 ser concluído, você deve ter cinco containers instalados, todos eles auxiliam na execução do Kafka, cada um com sua determinada responsabilidade, para executar comandos no kafka, é necessário entrar no broker, para isso digite: `docker exec -it broker /bin/bash`

Pronto você está dentro do seu broker, e pode trabalhar como: `Consumer` ou `Producer`

## Comandos Kafka

### Tópico

A criação de tópicos no Kafka, é feita dentro do broker, para isso utilize o comando:
`kafka-topics --bootstrap-server localhost:9092 --topic teste_leo --create --partitions 3 --replication-factor 1`

Onde `partitions` é o número de partições que sem seu tópico e `replication-factor` é a replicação do tópico nos demais nós do Cluster, como estamos utilizando o modelo local, devemos colocar somente 1 - caso coloque mais, dará erro.

Para listar os tópicos já criados: `kafka-topics --bootstrap-server localhost:9092 --list`

### Produtores

Os producers são os responsáveis por enviar os dados, abaixo estamos criando um producer para o topico `teste_leo`:
`kafka-console-producer --broker-list localhost:9092 --topic teste_leo`

### Consumidores

Os consumers são os responsáveis por receber os dados, podem ou não estar vinculados a um grupo, normalmente, estão vinculados.
Quando se cria um grupo é possível saber qual foi o último dado recebido, isso é identificado pelo `offset` e assim podemos ler somente os dados recentes.

O comando abaixo é para criar um grupo de recebimento de mensageria chamado `grupodoleo` que será atrelado ao tópico `teste_leo`
`kafka-console-consumer --bootstrap-server localhost:9092 --topic teste_leo --group grupodoleo`

A partir do momento que o grupo foi criado, um offset é armazenado, portanto é possível parar o consumer e mesmo assim receber todas as mensagens quando voltar, a partir do ultimo registro lido.

Caso precise zerar o offset, deve-se utilizar o comando: `kafka-consumer-groups --bootstrap-server localhost:9092 --group grupodoleo --reset-offsets --to-earliest --execute --topic`


## Kafka no Python


Para ler e enviar dados do Kafka pelo Python, é necessário instalar uma biblioteca do kafka, para isso abre o terminal e digite: `pip3 install kafka-python`

###  Producer
Após a instalação:
1. Abra o Python
2. No terminal entre no grupo de consumidor do tópico `teste_leo`
3. Escreva o código python abaixo:

        from kafka import KafkaProducer

        producer = KafkaProducer(bootstrap_servers='localhost:9092')

        producer.send('teste_leo', b'teste envio')

Deixe as duas aplicações abertas na sua máquina, e rode o código acima, verá a mensagem "teste envio", que é a mensagem enviada pelo producer.

### Resumo

Producer - Produtor dos dados
Consumer - Consumidor dos dados
Tópico - Local onde escreve os dados
Group - Grupo de consulta dos dados (para armazenar o offset)
Offset - Index de "onde parou a consulta dos dados" para ler à partir daí
    
