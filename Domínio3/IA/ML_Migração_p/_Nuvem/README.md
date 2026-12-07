# **AWS Cloud Practitioner — Domínio 3**

## **Inteligência Artificial, outros serviços e recuperação de desastres**

**Certificação:** AWS Certified Cloud Practitioner (CLF-C02)\
**Peso do domínio na prova:** 34%

## **1. Serviços de IA para imagem, voz e texto**

São serviços de inteligência artificial pré-treinados que permitem utilizar recursos de IA sem necessariamente desenvolver ou treinar modelos de Machine Learning.

| Serviço            | Funcionalidade                           | Exemplo de utilização                            |
| ------------------ | ---------------------------------------- | ------------------------------------------------ |
| Amazon Rekognition | Análise de imagens e vídeos              | Reconhecimento facial e identificação de objetos |
| Amazon Transcribe  | Converte áudio em texto                  | Transcrição de reuniões                          |
| Amazon Polly       | Converte texto em áudio                  | Narração automática de livros                    |
| Amazon Translate   | Tradução automática de textos            | Tradução de um site                              |
| Amazon Comprehend  | Processamento de linguagem natural (NLP) | Análise de sentimentos em avaliações de clientes |
| Amazon Textract    | Extração de textos e dados de documentos | Extração de informações de notas fiscais         |

### **Como memorizar para a prova**

![Como memorizar para a prova](/Domínio3/IA/ML_Migração_p/_Nuvem/images/image.png)

**Atenção:** o Rekognition analisa o conteúdo visual de imagens e vídeos, enquanto o Textract é especializado na extração de informações de documentos, incluindo tabelas e formulários.

## **2. Serviços de IA para conversação, busca e recomendação**

### **Amazon Lex**

Serviço utilizado para criar interfaces de conversação por voz e texto.

**Exemplo:** chatbot de um banco que permite consultar saldo, solicitar segunda via de cartão ou esclarecer dúvidas.

### **Amazon Connect**

Serviço de central de atendimento ao cliente (contact center) baseado em nuvem.

**Exemplo:** uma empresa que deseja disponibilizar atendimento telefônico, chat e direcionamento automático de clientes para atendentes.

O Amazon Connect pode utilizar o Amazon Lex para automatizar conversas.

### **Amazon Kendra**

Serviço de busca inteligente que utiliza Machine Learning para encontrar informações em documentos e conteúdos corporativos.

**Exemplo:** um funcionário pergunta qual é a política de férias da empresa, e o Kendra encontra a informação nos documentos internos.

### **Amazon Personalize**

Serviço de Machine Learning para criar recomendações personalizadas.

**Exemplo:** recomendar produtos em um e-commerce com base no histórico de compras e comportamento do cliente.

### **Amazon SageMaker AI**

Serviço gerenciado que permite construir, treinar e implantar modelos de Machine Learning.

Diferentemente dos serviços anteriores, que possuem funcionalidades específicas prontas para utilização, o SageMaker AI permite desenvolver modelos personalizados.

**Exemplo:** desenvolver um modelo para prever a inadimplência dos clientes de um banco.

### **Resumo para a prova**

| Serviço      | Palavra-chave                             |
| ------------ | ----------------------------------------- |
| Lex          | Chatbot                                   |
| Connect      | Central de atendimento                    |
| Kendra       | Busca inteligente                         |
| Personalize  | Recomendações personalizadas              |
| SageMaker AI | Construção e treinamento de modelos de ML |

## **3. Outros serviços AWS**

### **3.1. Desktops virtuais, IoT e desenvolvimento de aplicações**

| Serviço                     | Funcionalidade                                               | Exemplo                                                    |
| --------------------------- | ------------------------------------------------------------ | ---------------------------------------------------------- |
| Amazon WorkSpaces           | Desktops virtuais na nuvem                                   | Funcionário acessando seu ambiente de trabalho remotamente |
| Amazon AppStream 2.0        | Streaming de aplicações                                      | Utilizar um software sem instalá-lo localmente             |
| AWS IoT Core                | Conexão e comunicação de dispositivos IoT                    | Sensores de temperatura enviando dados para a AWS          |
| AWS AppSync                 | Criação de APIs gerenciadas, incluindo GraphQL               | Aplicações com atualização de dados em tempo real          |
| AWS Amplify                 | Desenvolvimento e implantação de aplicações web e mobile     | Criar e hospedar uma aplicação React                       |
| AWS Infrastructure Composer | Criação visual de arquiteturas de infraestrutura como código | Construir visualmente uma arquitetura serverless           |

### **WorkSpaces x AppStream 2.0**

![WorkSpaces x AppStream 2.0](/Domínio3/IA/ML_Migração_p/_Nuvem/images/image2.png)

### **3.2. Testes, orquestração e comunicação**

| Serviço            | Funcionalidade                                                     |
| ------------------ | ------------------------------------------------------------------ |
| AWS Device Farm    | Testar aplicações web e mobile em dispositivos e navegadores reais |
| AWS Step Functions | Orquestrar serviços e automatizar fluxos de trabalho               |
| AWS Ground Station | Controlar comunicações com satélites e receber seus dados          |
| Amazon Pinpoint    | Comunicação e engajamento de clientes por diferentes canais        |

**Exemplo de utilização do Step Functions:**

Em um pipeline de engenharia de dados, o Step Functions pode coordenar a execução de diferentes serviços, controlar falhas, realizar novas tentativas e definir a ordem de execução das tarefas.

![AWS Step Functions](/Domínio3/IA/ML_Migração_p/_Nuvem/images/image3.png)

**Observação:** Amazon Pinpoint tem encerramento de suporte anunciado para 30 de outubro de 2026, com funcionalidades de mensageria mantidas em serviços AWS End User Messaging. AppStream 2.0 também passou a ser chamado de Amazon WorkSpaces Applications. Mantenha atenção à nomenclatura utilizada no seu material de estudo.

## **4. Backup e recuperação de desastres**

### **AWS Backup**

Serviço gerenciado que permite centralizar e automatizar backups de recursos da AWS.

Principais funcionalidades:

- Automatização de backups.
- Definição de políticas de retenção.
- Gerenciamento centralizado.
- Cópias de backup entre regiões e contas, para recursos compatíveis.
- Restauração de dados.

Pode ser utilizado com serviços como Amazon EC2, EBS, RDS, DynamoDB, EFS e S3.

### **4.1. Conceitos de recuperação de desastres**

**Disaster Recovery (DR)** é o conjunto de estratégias utilizadas para recuperar sistemas, aplicações e dados após uma falha ou desastre.

Existem duas métricas fundamentais:

![Backup](/Domínio3/IA/ML_Migração_p/_Nuvem/images/image4.png)

**Exemplo:** uma empresa possui RPO de 1 hora e RTO de 4 horas.

Isso significa que ela aceita perder até uma hora de dados e permanecer até quatro horas com o sistema indisponível.

## **5. As quatro estratégias de recuperação de desastres**

### **5.1. Backup and Restore — Backup e restauração**

Os dados são armazenados em backups. Quando ocorre um desastre, a infraestrutura é recuperada e os dados são restaurados.

- Menor custo.
- Maior tempo de recuperação.
- Não exige uma infraestrutura secundária em funcionamento.

### **5.2. Pilot Light — Luz piloto**

Apenas os componentes essenciais do ambiente permanecem ativos na região de recuperação, como bancos de dados replicados.

Quando ocorre um desastre, os demais recursos são provisionados ou ativados.

- Custo relativamente baixo.
- Recuperação mais rápida que Backup and Restore.
- Ambiente secundário ainda não está completamente funcional.

### **5.3. Warm Standby — Espera aquecida**

Uma versão reduzida, mas completamente funcional, da aplicação permanece em execução em outra região.

Quando ocorre um desastre, essa infraestrutura aumenta sua capacidade para atender toda a demanda.

- Custo intermediário a alto.
- Recuperação rápida.
- Ambiente secundário funcional, porém com capacidade reduzida.

### **5.4. Multi-site Active/Active — Hot Site**

Na estratégia multi-site active/active, a aplicação permanece funcionando simultaneamente em múltiplas regiões, atendendo usuários.

Caso uma região apresente falhas, as demais continuam atendendo às solicitações.

- Maior custo.
- Menor tempo de recuperação.
- Alta disponibilidade.
- RPO e RTO potencialmente próximos de zero.

### **Comparação visual das quatro estratégias**

![Comparação](/Domínio3/IA/ML_Migração_p/_Nuvem/images/image5.PNG)

| Estratégia               | RPO típico      | RTO típico         | Custo |
| ------------------------ | --------------- | ------------------ | ----- |
| Backup and Restore       | Horas           | Horas              | $     |
| Pilot Light              | Minutos         | Dezenas de minutos | $$    |
| Warm Standby             | Segundos        | Minutos            | $$$   |
| Multi-site Active/Active | Próximo de zero | Próximo de zero    | $$$$  |

Esses tempos são ilustrativos, não garantias. Dependem da arquitetura e da implementação.

**Regra para memorizar:** quanto mais recursos permanecem ativos na infraestrutura secundária, maior tende a ser o custo e menor o tempo de recuperação.
