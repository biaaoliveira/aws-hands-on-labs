# **AWS Cloud Practitioner — Domínio 3**

## **Integração de aplicações, monitoramento e implantação**

## **1. Integração de aplicações**

### **Desacoplar para escalar**

O desacoplamento consiste em tornar os componentes de uma aplicação menos dependentes uns dos outros, permitindo que funcionem e escalem de maneira independente.

Por exemplo, em um e-commerce, o serviço de pedidos não precisa esperar que o serviço de pagamento termine seu processamento para continuar recebendo novos pedidos.

![alt text](/Domínio3/Integração_Monitoramento_E_Implantação/images/image-1.png)

#### **Arquitetura acoplada**

#### **Arquitetura desacoplada**

### **Comunicação síncrona x assíncrona**

| Síncrona                         | Assíncrona                                    |
| -------------------------------- | --------------------------------------------- |
| Aguarda uma resposta             | Não precisa aguardar uma resposta imediata    |
| Comunicação direta               | Pode utilizar filas de mensagens              |
| Maior dependência entre serviços | Menor dependência entre serviços              |
| Exemplo: consulta a uma API      | Exemplo: processamento de pedidos em uma fila |

### **Amazon SQS (Simple Queue Service)**

Serviço gerenciado de filas de mensagens utilizado para desacoplar aplicações.

As mensagens ficam armazenadas na fila até serem consumidas e processadas.

Existem dois tipos principais de filas:

- **Standard:** alta capacidade de processamento, sem garantia de ordem e com possibilidade de mensagens duplicadas.
- **FIFO:** preserva a ordem dentro de cada grupo de mensagens e oferece mecanismos de deduplicação.

### **Amazon SNS (Simple Notification Service)**

Serviço de publicação e assinatura de mensagens (Pub/Sub). Permite distribuir uma mensagem para vários destinatários.

![alt text](/Domínio3/Integração_Monitoramento_E_Implantação/images/image-2.png)

**Diferença principal:** SQS armazena mensagens em uma fila para processamento. SNS distribui mensagens para assinantes.

### **Amazon Kinesis**

Serviço utilizado para ingestão e processamento de fluxos de dados em tempo real.

Exemplos de utilização: dados de sensores, cliques em sites, transações financeiras e logs de aplicações.

### **Amazon MQ**

Serviço gerenciado de brokers de mensagens, compatível com Apache ActiveMQ e RabbitMQ.

É indicado principalmente para migração de aplicações existentes que utilizam protocolos tradicionais de mensageria.

**Dica de prova:** aplicações nativas da AWS que precisam de filas e notificações remetem ao SQS e SNS. Aplicações legadas que utilizam protocolos como MQTT ou AMQP remetem ao Amazon MQ.

## **2. Monitoramento e auditoria**

### **Amazon CloudWatch**

Serviço de monitoramento de recursos, aplicações e desempenho na AWS.

| Métrica                | O que monitora                           |
| ---------------------- | ---------------------------------------- |
| CPUUtilization         | Utilização da CPU                        |
| NetworkIn / NetworkOut | Tráfego de rede                          |
| StatusCheckFailed      | Falhas nas verificações de status da EC2 |
| Invocations            | Invocações de funções Lambda             |
| Duration               | Tempo de execução da Lambda              |
| Errors                 | Erros de execução da Lambda              |

A utilização de memória RAM de uma EC2 não é coletada por padrão. Para isso, pode-se utilizar o CloudWatch Agent.

### **CloudWatch Alarms e Logs**

O **CloudWatch Alarms** permite configurar alarmes com base em métricas. O **CloudWatch Logs** permite armazenar, consultar e analisar logs.

![alt text](/Domínio3/Integração_Monitoramento_E_Implantação/images/image-3.png)


### **Amazon EventBridge**

Serviço de integração baseado em eventos. Permite executar ações automaticamente quando determinado evento acontece ou por meio de agendamentos.

Exemplo: executar uma função Lambda diariamente às 8h utilizando o EventBridge Scheduler.

### **AWS CloudTrail**

Serviço de auditoria que registra atividades e chamadas de API realizadas na conta AWS.

Permite identificar quem realizou uma ação, qual ação foi realizada, quando aconteceu e de onde partiu a solicitação.

Exemplo: descobrir qual usuário excluiu uma instância EC2.

### **AWS X-Ray**

Serviço de rastreamento de aplicações distribuídas, utilizado para identificar erros, gargalos e problemas de desempenho ao longo das requisições.

### **AWS Health Dashboard**

Apresenta informações sobre eventos de integridade dos serviços AWS, incluindo interrupções, manutenções e eventos que podem afetar os recursos da sua conta.

### **Diferenças importantes para a prova**

| Serviço          | Finalidade                                           |
| ---------------- | ---------------------------------------------------- |
| CloudWatch       | Monitorar métricas, logs e desempenho                |
| CloudTrail       | Auditar ações e chamadas de API                      |
| EventBridge      | Automatizar ações baseadas em eventos                |
| X-Ray            | Rastrear requisições e identificar gargalos          |
| Health Dashboard | Acompanhar problemas e eventos da infraestrutura AWS |

## **3. Infraestrutura como código e implantação**

### **AWS CloudFormation**

Serviço de infraestrutura como código (IaC) que permite criar e gerenciar recursos AWS automaticamente por meio de templates escritos em JSON ou YAML.

Em vez de criar manualmente uma VPC, uma EC2 e um bucket S3, podemos definir todos esses recursos em um arquivo.

Criação automatizada e padronizada de recursos AWS.

![alt text](/Domínio3/Integração_Monitoramento_E_Implantação/images/image-4.png)

Principais benefícios: automação, versionamento, padronização, reutilização e redução de erros manuais.

### **AWS CDK (Cloud Development Kit)**

Permite definir infraestrutura como código utilizando linguagens de programação, como Python, TypeScript, Java e C#.

O CDK gera templates do CloudFormation.

### **AWS Elastic Beanstalk**

Serviço que facilita a implantação de aplicações sem que o desenvolvedor precise configurar manualmente toda a infraestrutura.

Pode gerenciar o provisionamento de instâncias EC2, balanceamento de carga, Auto Scaling e monitoramento.

| Serviço           | Como funciona                                       |
| ----------------- | --------------------------------------------------- |
| CloudFormation    | Define infraestrutura com JSON ou YAML              |
| CDK               | Define infraestrutura com linguagens de programação |
| Elastic Beanstalk | Facilita a implantação de aplicações                |

## **4. Ferramentas de desenvolvedor — CI/CD**

CI/CD é uma prática de automação que permite integrar, testar e entregar alterações de código com maior frequência e segurança.

![alt text](/Domínio3/Integração_Monitoramento_E_Implantação/images/image-5.png)

### **AWS CodeCommit**

Repositório Git privado e gerenciado pela AWS, semelhante ao GitHub na função de versionamento de código.

### **AWS CodeBuild**

Serviço serverless que compila código-fonte, executa testes e gera pacotes para implantação. A cobrança é baseada no uso dos recursos de build.

### **AWS CodeDeploy**

Automatiza a implantação de aplicações em instâncias EC2, servidores locais, AWS Lambda e Amazon ECS.

### **AWS CodePipeline**

Orquestra as etapas de integração e entrega contínua (CI/CD).

### **AWS CodeArtifact**

Serviço gerenciado para armazenamento e compartilhamento de pacotes e dependências, como pip, npm, Maven e NuGet.

**Atenção:** embora a imagem da aula apresente o CodePipeline no final, ele não representa uma etapa posterior ao CodeDeploy. Ele é responsável por orquestrar todo o fluxo.

## **5. AWS Systems Manager (SSM)**

Serviço utilizado para gerenciamento operacional de recursos e servidores na AWS e em ambientes locais.

| Recurso         | Finalidade                                           |
| --------------- | ---------------------------------------------------- |
| Session Manager | Acessar servidores sem precisar abrir a porta SSH 22 |
| Patch Manager   | Automatizar atualizações e patches                   |
| Run Command     | Executar comandos remotamente                        |
| Parameter Store | Armazenar parâmetros e configurações                 |
| Automation      | Automatizar tarefas operacionais                     |

## **6. Resumo — Qual serviço utilizar?**

Esta é a associação mais importante para memorizar para a certificação AWS Cloud Practitioner.

| Necessidade                                        | Serviço AWS       |
| -------------------------------------------------- | ----------------- |
| Desacoplar aplicações com filas                    | SQS               |
| Enviar mensagens para vários destinatários         | SNS               |
| Processar fluxos de dados em tempo real            | Kinesis           |
| Migrar mensageria de aplicações legadas            | Amazon MQ         |
| Monitorar utilização de CPU                        | CloudWatch        |
| Armazenar logs de aplicações                       | CloudWatch Logs   |
| Identificar quem excluiu um recurso                | CloudTrail        |
| Automatizar ações a partir de eventos              | EventBridge       |
| Identificar gargalos em aplicações                 | X-Ray             |
| Consultar problemas nos serviços AWS               | Health Dashboard  |
| Criar infraestrutura com YAML ou JSON              | CloudFormation    |
| Criar infraestrutura com Python                    | CDK               |
| Implantar aplicações com infraestrutura gerenciada | Elastic Beanstalk |
| Versionar código                                   | CodeCommit        |
| Compilar e testar código                           | CodeBuild         |
| Automatizar deploy                                 | CodeDeploy        |
| Orquestrar CI/CD                                   | CodePipeline      |
| Armazenar dependências                             | CodeArtifact      |
| Gerenciar servidores e patches                     | Systems Manager   |