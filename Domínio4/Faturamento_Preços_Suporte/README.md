# **AWS Cloud Practitioner — Domínio 4**

## **Faturamento, preços e suporte**

**Certificação:** AWS Certified Cloud Practitioner (CLF-C02)\
**Peso na prova:** 12%

Neste domínio, estudaremos como a AWS cobra pelos seus serviços, como reduzir e monitorar custos, como administrar múltiplas contas e quais recursos de suporte estão disponíveis.

O mais importante para a prova é saber identificar **qual serviço ou estratégia utilizar em cada cenário**, sem necessariamente decorar os valores cobrados.

## **1. Modelos de preços da AWS**

A AWS apresenta quatro princípios de precificação.

| Modelo                 | Explicação                                                                     |
| ---------------------- | ------------------------------------------------------------------------------ |
| Pay as you go          | Pague apenas pelo que utilizar.                                                |
| Pay less by using more | Quanto maior o volume de utilização, menor pode ser o preço por unidade.       |
| Save when you commit   | Economize assumindo compromissos de utilização por determinado período.        |
| Pay less as AWS grows  | A AWS pode reduzir seus preços à medida que cresce e ganha economia de escala. |

### **Opções de compra de computação**

| Modelo             | Característica                                                           | Indicação                                 |
| ------------------ | ------------------------------------------------------------------------ | ----------------------------------------- |
| On-Demand          | Sem compromisso de longo prazo                                           | Cargas imprevisíveis                      |
| Reserved Instances | Compromisso de 1 ou 3 anos                                               | Cargas previsíveis                        |
| Savings Plans      | Compromisso de consumo em dólares por hora, por 1 ou 3 anos              | Uso contínuo de computação                |
| Spot Instances     | Utilização da capacidade ociosa da AWS, com possibilidade de interrupção | Processamento em lote e tarefas flexíveis |
| Dedicated Hosts    | Servidor físico dedicado ao cliente                                      | Licenciamento e conformidade              |

As instâncias Spot podem oferecer descontos de até 90% em relação ao preço On-Demand.

**Atenção para a prova:** se a aplicação não puder tolerar interrupções, Spot Instances provavelmente não será a melhor resposta.

## **2. AWS Free Tier — Plano gratuito**

O AWS Free Tier permite experimentar serviços da AWS sem custos, respeitando determinadas condições e limites de utilização.

### **Modelo tradicional**

- **12 Months Free:** serviços gratuitos dentro de determinados limites durante 12 meses.
- **Always Free:** serviços com franquias gratuitas recorrentes, mesmo após o primeiro ano.
- **Free Trials:** períodos de experimentação de determinados serviços.

### **Novo modelo**

Para novas contas, a AWS introduziu em julho de 2025 um modelo baseado em créditos, com até US$ 200 em créditos e um plano gratuito de até seis meses.

Alguns exemplos de serviços que possuem franquias gratuitas são AWS Lambda, Amazon DynamoDB, Amazon SQS e Amazon SNS.

**Atenção:** gratuito não significa ilimitado. É necessário acompanhar o consumo e as condições aplicáveis à conta.

## **3. Como a AWS cobra pelos serviços**

Os três principais fatores de cobrança da AWS são:

- Computação (Compute).
- Armazenamento (Storage).
- Transferência de dados (Data Transfer).

### **3.1. Computação**

| Serviço          | Como é cobrado                                                     |
| ---------------- | ------------------------------------------------------------------ |
| Amazon EC2       | Tempo de utilização, tipo de instância e opção de compra.          |
| AWS Lambda       | Quantidade de solicitações, duração da execução e memória alocada. |
| AWS Fargate      | Recursos de CPU e memória utilizados durante a execução.           |
| Amazon Lightsail | Pacotes com preços mensais predefinidos.                           |

Uma instância EC2 desligada normalmente deixa de gerar custos de computação, mas seus volumes EBS e outros recursos associados podem continuar gerando cobranças.

### **3.2. Armazenamento**

| Serviço    | Como é cobrado                                                                                     |
| ---------- | -------------------------------------------------------------------------------------------------- |
| Amazon S3  | Volume armazenado, classe de armazenamento, solicitações e recuperação de dados, quando aplicável. |
| Amazon EBS | Capacidade provisionada e, dependendo do tipo, IOPS e throughput.                                  |
| Amazon EFS | Volume armazenado, classe de armazenamento e throughput, conforme configuração.                    |
| S3 Glacier | Armazenamento, recuperação de dados e possíveis cobranças por exclusão antecipada.                 |

**Exemplo:** se você provisionar um volume EBS de 100 GB e utilizar apenas 20 GB, pagará pelos 100 GB provisionados.

### **3.3. Banco de dados**

| Serviço         | Como é cobrado                                                                    |
| --------------- | --------------------------------------------------------------------------------- |
| Amazon RDS      | Instâncias, armazenamento, backups adicionais e outros recursos utilizados.       |
| Amazon DynamoDB | Operações de leitura e escrita ou capacidade provisionada, além do armazenamento. |
| Amazon Aurora   | Computação, armazenamento e, dependendo da configuração, operações de I/O.        |
| Amazon Redshift | Capacidade computacional e armazenamento, conforme a modalidade.                  |

### **3.4. CDN — Amazon CloudFront**

No modelo sob demanda, os principais fatores de cobrança são:

- Quantidade de solicitações.
- Transferência de dados para os usuários.
- Localização geográfica da entrega.
- Recursos adicionais contratados.

O CloudFront também pode ajudar a reduzir solicitações e transferências na origem por meio do cache.

## **4. Custos de rede**

A transferência de dados pode gerar custos diferentes dependendo da origem e do destino.

![Custos de Rede](/Domínio4/Faturamento_Preços_Suporte/images/image1.PNG)

| Transferência                  | Cobrança geral                           |
| ------------------------------ | ---------------------------------------- |
| Internet → AWS                 | Geralmente gratuita                      |
| AWS → Internet                 | Pode ser cobrada                         |
| Mesma AZ utilizando IP privado | Geralmente gratuita entre instâncias EC2 |
| Entre diferentes AZs           | Pode ser cobrada                         |
| Entre diferentes regiões       | Geralmente cobrada                       |
| Utilização de NAT Gateway      | Cobrança por tempo e dados processados   |
| Endereço IPv4 público          | Geralmente cobrado por hora              |

Utilizar endereços IP privados para comunicação interna pode reduzir custos, além de evitar a exposição desnecessária de recursos à internet.

Entretanto, utilizar IP privado não elimina automaticamente todos os custos de transferência.

## **5. Savings Plans e AWS Compute Optimizer**

### **AWS Savings Plans**

Modelo de desconto baseado no compromisso de consumo de computação por um período de um ou três anos.

| Tipo                       | Característica                                                       |
| -------------------------- | -------------------------------------------------------------------- |
| Compute Savings Plans      | Maior flexibilidade, abrangendo EC2, Lambda e Fargate.               |
| EC2 Instance Savings Plans | Compromisso com uma família de instâncias EC2 em determinada região. |

Exemplo: uma empresa mantém aplicações funcionando continuamente. Em vez de pagar sempre o preço On-Demand, pode assumir um compromisso de consumo e obter descontos.

### **AWS Compute Optimizer**

Analisa a utilização dos recursos e recomenda configurações mais adequadas, utilizando métricas e machine learning.

Exemplo: uma instância EC2 possui 16 GB de memória, mas sua carga de trabalho utiliza muito menos. O Compute Optimizer pode recomendar uma instância menor, desde que as métricas disponíveis sustentem essa recomendação.

**Diferença para a prova:**

- Savings Plans: economizar por meio de compromisso de consumo.
- Compute Optimizer: economizar dimensionando corretamente os recursos (rightsizing).

## **6. Ferramentas de gerenciamento de custos**

O gerenciamento financeiro na AWS pode ser dividido em três etapas: estimar, acompanhar e alertar.

![Custos](/Domínio4/Faturamento_Preços_Suporte/images/image2.PNG)

### **6.1. AWS Pricing Calculator**

Permite estimar o custo de uma arquitetura antes de implementá-la.

Exemplo: calcular quanto custaria uma infraestrutura com duas instâncias EC2, um banco RDS e um bucket S3.

### **6.2. AWS Cost Explorer**

Permite visualizar, analisar e prever os custos da AWS.

- Histórico de gastos.
- Gastos por serviço, região ou conta.
- Previsão de custos futuros.
- Identificação de tendências de consumo.

### **6.3. AWS Cost and Usage Report (CUR)**

Fornece relatórios detalhados sobre custos e utilização dos serviços AWS.

Os dados podem ser disponibilizados no S3 e analisados utilizando serviços como Athena e QuickSight.

É indicado quando a empresa precisa realizar análises financeiras mais detalhadas e personalizadas.

### **6.4. AWS Budgets**

Permite definir orçamentos e receber alertas quando os gastos reais ou previstos atingirem determinados limites.

![Budgets](/Domínio4/Faturamento_Preços_Suporte/images/image3.PNG)

O AWS Budgets não interrompe automaticamente todos os serviços ao atingir o orçamento. É possível configurar determinadas ações adicionais, mas um alerta, por si só, não impede novas cobranças.

### **6.5. Amazon CloudWatch**

Além de monitorar recursos e aplicações, permite configurar alarmes relacionados às cobranças estimadas da AWS.

Exemplo: enviar uma notificação via SNS quando a cobrança estimada ultrapassar US$ 50.

### **6.6. AWS Cost Anomaly Detection**

Utiliza machine learning para identificar comportamentos anormais nos gastos.

Exemplo:

US$ 0US$ 25US$ 50US$ 75US$ 100SegTerQuaQuiSexSábDom

Uma empresa costuma gastar aproximadamente US$ 10 por dia, mas inesperadamente passa a gastar US$ 85. O serviço identifica essa anomalia e pode enviar uma notificação.

### **6.7. AWS Service Quotas**

Permite consultar e gerenciar os limites de utilização dos serviços AWS, além de solicitar aumentos de cotas.

Exemplo: consultar o limite de vCPUs disponíveis para instâncias EC2 em determinada região.

Não é uma ferramenta de orçamento financeiro, mas ajuda a controlar limites operacionais.

### **Comparação das ferramentas**

| Ferramenta             | Palavra-chave na prova            |
| ---------------------- | --------------------------------- |
| Pricing Calculator     | Estimativa antes da implantação   |
| Cost Explorer          | Visualização e previsão de gastos |
| AWS Budgets            | Orçamentos e alertas              |
| CloudWatch             | Alarmes e métricas                |
| Cost Anomaly Detection | Gastos anormais                   |
| Cost and Usage Report  | Relatórios detalhados             |
| Service Quotas         | Limites de recursos               |
| Compute Optimizer      | Dimensionamento adequado          |

## **7. Gerenciamento de múltiplas contas**

Imagine uma empresa que possui diferentes departamentos, projetos e ambientes. Em vez de colocar todos os recursos em uma única conta AWS, ela pode separar suas operações em várias contas.

### **7.1. AWS Organizations**

Permite gerenciar centralmente múltiplas contas AWS.

![AWS Organizations](/Domínio4/Faturamento_Preços_Suporte/images/image4.PNG)

Principais funcionalidades:

- Gerenciamento centralizado de contas.
- Faturamento consolidado (Consolidated Billing).
- Organização de contas em unidades organizacionais (OUs).
- Aplicação de políticas centralizadas.
- Possibilidade de compartilhar determinados descontos entre contas.

O faturamento consolidado permite receber uma única cobrança referente às contas da organização e aproveitar determinados descontos por volume.

### **7.2. Service Control Policies (SCPs)**

São políticas utilizadas no AWS Organizations para estabelecer os limites máximos de permissões das contas-membro.

Exemplo: uma empresa deseja impedir que qualquer conta de desenvolvimento crie recursos fora da região de São Paulo.

Ela pode utilizar uma SCP para estabelecer essa restrição.

**Importante:** SCPs não concedem permissões. Elas limitam as permissões que podem ser utilizadas.

### **7.3. AWS Control Tower**

Facilita a criação e a governança de ambientes AWS com múltiplas contas, seguindo boas práticas.

Utiliza o AWS Organizations e outros serviços para estabelecer uma estrutura padronizada, chamada de *Landing Zone*.

**Diferença:**

- Organizations: organiza e gerencia contas.
- Control Tower: estabelece e automatiza a governança dessas contas.
- SCP: restringe as permissões disponíveis.

### **7.4. AWS Resource Access Manager (RAM)**

Permite compartilhar recursos AWS compatíveis entre diferentes contas.

Exemplo: uma empresa possui uma VPC centralizada e deseja compartilhar determinadas sub-redes com outras contas.

O RAM permite compartilhar esses recursos sem precisar duplicá-los.

### **7.5. AWS Service Catalog**

Permite criar um catálogo de produtos e configurações previamente aprovados pela organização.

Exemplo: uma empresa permite que seus desenvolvedores criem instâncias EC2, mas somente utilizando configurações aprovadas pela equipe de segurança.

O Service Catalog disponibiliza essas configurações padronizadas para implantação.

| Serviço         | Finalidade                                    |
| --------------- | --------------------------------------------- |
| Organizations   | Gerenciar contas                              |
| SCP             | Limitar permissões                            |
| Control Tower   | Automatizar governança                        |
| RAM             | Compartilhar recursos                         |
| Service Catalog | Disponibilizar recursos previamente aprovados |

## **8. Suporte e ecossistema AWS**

### **8.1. AWS Trusted Advisor**

Analisa o ambiente AWS e oferece recomendações baseadas em boas práticas.

![AWS Trusted Advisor](/Domínio4/Faturamento_Preços_Suporte/images/image5.PNG)

O conjunto de verificações disponíveis depende do plano de suporte contratado.

### **Trusted Advisor x Compute Optimizer**

| Trusted Advisor                                   | Compute Optimizer                         |
| ------------------------------------------------- | ----------------------------------------- |
| Avaliação ampla do ambiente                       | Avaliação do dimensionamento dos recursos |
| Segurança, custos, desempenho e outras categorias | Utilização e eficiência dos recursos      |
| Recomenda boas práticas                           | Recomenda configurações mais adequadas    |

### **8.2. Planos de suporte da AWS**

**Atenção:** a AWS está passando por uma atualização nos planos de suporte. Como muitos materiais preparatórios para a CLF-C02 ainda utilizam os planos tradicionais, é importante conhecer os dois modelos.

#### **Planos tradicionais**

| Plano              | Características                                 | Tempo de resposta para o caso mais crítico disponível |
| ------------------ | ----------------------------------------------- | ----------------------------------------------------- |
| Basic              | Gratuito, documentação e suporte de faturamento | Sem suporte técnico individual                        |
| Developer          | Desenvolvimento e testes                        | 12 horas úteis                                        |
| Business           | Suporte técnico 24/7 para produção              | 1 hora                                                |
| Enterprise On-Ramp | Aplicações críticas e acesso a um grupo de TAMs | 30 minutos                                            |
| Enterprise         | Aplicações de missão crítica e TAM designado    | 15 minutos                                            |

**TAM — Technical Account Manager:** gerente técnico de contas que auxilia a empresa com orientações técnicas, planejamento e boas práticas.

#### **Novos planos de suporte**

| Plano              | Características                                                              |
| ------------------ | ---------------------------------------------------------------------------- |
| Basic              | Suporte gratuito                                                             |
| Business Support+  | Suporte técnico 24/7 e resposta a incidentes críticos em menos de 30 minutos |
| Enterprise Support | TAM designado e resposta a incidentes críticos em até 15 minutos             |
| Unified Operations | Suporte especializado para aplicações de missão crítica                      |

Os planos tradicionais Developer, Business e Enterprise On-Ramp têm descontinuação prevista para 1º de janeiro de 2027, exceto na região AWS GovCloud (US).&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

AWS Support+1



## **9. Ecossistema AWS**

A AWS disponibiliza diferentes recursos para aprendizado, contratação de soluções, orientação técnica e suporte.

| Recurso                   | Finalidade                                                                           |
| ------------------------- | ------------------------------------------------------------------------------------ |
| AWS Documentation         | Documentação oficial dos serviços.                                                   |
| AWS Whitepapers           | Documentos técnicos sobre arquitetura e boas práticas.                               |
| AWS re:Post               | Comunidade de perguntas e respostas técnicas.                                        |
| AWS Knowledge Center      | Soluções para problemas e dúvidas frequentes.                                        |
| AWS Skill Builder         | Cursos e treinamentos.                                                               |
| AWS Marketplace           | Compra e contratação de soluções de terceiros.                                       |
| AWS Partner Network (APN) | Rede de empresas parceiras especializadas em AWS.                                    |
| AWS Professional Services | Especialistas que auxiliam empresas em projetos e adoção da nuvem.                   |
| AWS IQ                    | Contratação de especialistas independentes certificados pela AWS.                    |
| AWS Health Dashboard      | Informações sobre a integridade dos serviços e eventos que podem afetar os recursos. |
| AWS Support Center        | Abertura e acompanhamento de chamados de suporte.                                    |

### **Diferenças importantes**

| Necessidade                               | Recurso                   |
| ----------------------------------------- | ------------------------- |
| Contratar um software de terceiros        | AWS Marketplace           |
| Encontrar uma empresa parceira            | AWS Partner Network       |
| Obter ajuda especializada em uma migração | AWS Professional Services |
| Tirar dúvidas com a comunidade            | AWS re:Post               |
| Verificar indisponibilidade de serviços   | AWS Health Dashboard      |
| Receber recomendações de boas práticas    | AWS Trusted Advisor       |

## **10. Boas práticas de gerenciamento de contas**

### **Segurança**

- Ativar MFA no usuário root.
- Não utilizar o usuário root para atividades cotidianas.
- Não criar chaves de acesso para o usuário root.
- Aplicar o princípio do menor privilégio.
- Utilizar IAM Identity Center para centralizar o acesso a múltiplas contas.
- Separar ambientes de desenvolvimento, testes e produção.
- Utilizar CloudTrail para auditoria de atividades.

### **Controle financeiro**

- Configurar alertas no AWS Budgets.
- Acompanhar gastos pelo Cost Explorer.
- Excluir recursos que não estão sendo utilizados.
- Utilizar Auto Scaling conforme a demanda.
- Dimensionar corretamente os recursos.
- Utilizar classes de armazenamento adequadas.
- Avaliar Savings Plans para cargas previsíveis.
- Monitorar o consumo do Free Tier.
- Utilizar tags de alocação de custos.

### **Tags de alocação de custos (Cost Allocation Tags)**

São etiquetas que permitem identificar e categorizar recursos, facilitando a distribuição dos custos.

Por exemplo, uma empresa pode utilizar as seguintes tags:

| Recurso | Departamento | Ambiente        | Custo ilustrativo |
| ------- | ------------ | --------------- | ----------------- |
| EC2     | Engenharia   | Produção        | US$ 100           |
| S3      | Engenharia   | Desenvolvimento | US$ 30            |
| RDS     | Financeiro   | Produção        | US$ 150           |
| Lambda  | Marketing    | Desenvolvimento | US$ 20            |

![Texto alternativo](/Domínio4/Faturamento_Preços_Suporte/images/image6.PNG)

## **11. Resumo para memorizar antes da prova**

| Quando a questão mencionar...          | Pense em...            |
| -------------------------------------- | ---------------------- |
| Pagar somente pelo uso                 | On-Demand              |
| Cargas que toleram interrupções        | Spot Instances         |
| Compromisso de consumo por 1 ou 3 anos | Savings Plans          |
| Estimar custos antes de criar recursos | Pricing Calculator     |
| Analisar gastos históricos             | Cost Explorer          |
| Prever gastos futuros                  | Cost Explorer          |
| Definir um orçamento                   | AWS Budgets            |
| Identificar gastos inesperados         | Cost Anomaly Detection |
| Relatório detalhado de faturamento     | Cost and Usage Report  |
| Instâncias superdimensionadas          | Compute Optimizer      |
| Recomendações gerais de boas práticas  | Trusted Advisor        |
| Faturamento consolidado                | AWS Organizations      |
| Limitar permissões de contas           | SCP                    |
| Governança de múltiplas contas         | Control Tower          |
| Compartilhar recursos entre contas     | RAM                    |
| Catálogo de recursos aprovados         | Service Catalog        |
| Identificar custos por departamento    | Cost Allocation Tags   |
| Limites de utilização dos serviços     | Service Quotas         |
| Comprar soluções de terceiros          | AWS Marketplace        |
| Gerente técnico de contas              | TAM                    |
| Integridade dos serviços AWS           | AWS Health             |
