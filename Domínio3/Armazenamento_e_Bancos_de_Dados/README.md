# Domínio 3 — Armazenamento, Bancos de Dados e Analytics ☁️

## 1. Amazon S3 — Simple Storage Service

Serviço de **armazenamento de objetos**, altamente escalável e gerenciado pela AWS. Não é um disco para instalar um sistema operacional nem um sistema de arquivos tradicional.

### Buckets e objetos

- **Bucket:** contêiner que armazena objetos. É criado em uma região AWS.
- **Objeto:** arquivo e seus metadados. Cada objeto possui uma chave (*key*) que o identifica dentro do bucket.
- **Casos de uso:** backups, imagens, vídeos, logs, data lakes, arquivos estáticos e arquivamento de dados.

### Segurança e recursos

- **Segurança:** buckets e objetos são privados por padrão. IAM Policies e Bucket Policies controlam o acesso; S3 Block Public Access ajuda a impedir exposição pública.
- **Criptografia:** novos uploads são criptografados em repouso por padrão com SSE-S3. É possível usar AWS KMS para maior controle das chaves. HTTPS protege os dados em trânsito.
- **Site estático:** hospeda HTML, CSS e JavaScript, mas não executa código de backend. O endpoint de site do S3 não oferece HTTPS diretamente; CloudFront é uma opção para disponibilizá-lo com HTTPS.
- **Versionamento:** mantém diferentes versões de um objeto e ajuda a recuperar sobrescritas ou exclusões acidentais.
- **Replicação:** copia objetos de forma assíncrona entre buckets na mesma região (SRR) ou em regiões diferentes (CRR). Exige versionamento nos buckets envolvidos.
- **Lifecycle:** automatiza a transição entre classes de armazenamento e a expiração de objetos.

### Durabilidade × disponibilidade

**Durabilidade:** probabilidade de os dados permanecerem intactos, sem perda.

**Disponibilidade:** capacidade de acessar os dados quando necessário.

O S3 Standard foi projetado para 99,999999999% de durabilidade (11 noves) e 99,99% de disponibilidade. São métricas diferentes!

### Classes de armazenamento

| Classe | Quando usar |
|---|---|
| S3 Standard | Dados acessados frequentemente. |
| S3 Intelligent-Tiering | Padrão de acesso desconhecido ou variável; movimentação automática entre camadas. |
| S3 Standard-IA | Acesso pouco frequente, mas recuperação imediata; múltiplas AZs. |
| S3 One Zone-IA | Acesso pouco frequente; dados recriáveis armazenados em uma única AZ. |
| S3 Glacier Instant Retrieval | Arquivamento com recuperação em milissegundos. |
| S3 Glacier Flexible Retrieval | Arquivamento com recuperação de minutos a horas. |
| S3 Glacier Deep Archive | Retenção de longo prazo; recuperação em horas. |
| S3 Express One Zone | Acesso de altíssimo desempenho e baixa latência em uma única AZ. |

**Atenção:** classes mais baratas para armazenar podem ter custos de recuperação e períodos mínimos de cobrança.

### AWS Storage Gateway — armazenamento híbrido

Conecta ambientes locais (*on-premises*) ao armazenamento na AWS.

- **S3 File Gateway:** acesso a arquivos via NFS/SMB, armazenados como objetos no S3.
- **Volume Gateway:** apresenta volumes de bloco via iSCSI.
- **Tape Gateway:** substitui bibliotecas de fitas físicas por fitas virtuais.

## 2. Bancos de dados

### Relacional × NoSQL

| Relacional | NoSQL |
|---|---|
| Tabelas, linhas e relacionamentos | Modelos como chave-valor e documentos |
| Normalmente utiliza SQL | Forma de consulta depende do banco |
| Ex.: RDS e Aurora | Ex.: DynamoDB |

### Amazon RDS — Relational Database Service

Banco de dados relacional gerenciado. A AWS cuida de tarefas como infraestrutura, backups automatizados e manutenção do mecanismo, conforme a configuração. O cliente continua responsável pelos dados, acessos e configurações.

Suporta mecanismos como MySQL, PostgreSQL, MariaDB, SQL Server, Oracle e Db2.

### Amazon Aurora

Banco relacional da AWS, compatível com MySQL e PostgreSQL, disponível pelo RDS. Possui armazenamento distribuído entre múltiplas AZs.

**Aurora Serverless v2:** ajusta automaticamente a capacidade de computação conforme a demanda. Nem toda implantação do RDS ou Aurora é serverless.

### RDS: Read Replica × Multi-AZ × Multi-Region

| Recurso | Objetivo principal |
|---|---|
| Read Replica | Escalar consultas de leitura. |
| Multi-AZ | Alta disponibilidade e failover em caso de falha. |
| Multi-Region | Recuperação de desastres e/ou leitura próxima de usuários de outras regiões. |

**Dica de prova:** na implantação Multi-AZ tradicional com uma instância standby, ela não atende consultas de leitura. Já o RDS Multi-AZ DB Cluster possui instâncias leitoras. Replicação entre regiões depende do mecanismo e da configuração.

### Amazon ElastiCache

Serviço gerenciado de cache em memória, com Valkey, Redis OSS e Memcached. Reduz a latência e a quantidade de consultas ao banco principal.

### Amazon DynamoDB

Banco NoSQL **serverless**, gerenciado, de chave-valor e documentos. Oferece desempenho de milissegundos de um dígito e escalabilidade automática conforme o modo de capacidade escolhido.

### Bancos especializados

| Serviço | Especialidade |
|---|---|
| Amazon Neptune | Grafos: conexões e relacionamentos complexos. |
| Amazon DocumentDB | Documentos, com compatibilidade com APIs do MongoDB. |
| Amazon Keyspaces | Banco compatível com Apache Cassandra. |
| Amazon MemoryDB | Banco em memória com durabilidade. |

## 3. Analytics e migração de dados

| Serviço | Para que serve |
|---|---|
| Amazon Redshift | Data warehouse para análises SQL em grandes volumes de dados. |
| Amazon EMR | Processamento de big data com frameworks como Spark e Hadoop. |
| Amazon Athena | Consultas SQL serverless diretamente em dados, principalmente no S3. |
| Amazon QuickSight | Business Intelligence: dashboards e visualizações. |
| AWS Glue | Integração de dados e ETL serverless; inclui o Data Catalog para metadados. |
| AWS DMS | Migração e replicação de dados entre bancos, inclusive com captura contínua de alterações (CDC). |

### Exemplo de pipeline de dados

CSV no S3 → Glue transforma em Parquet e cataloga os dados → Athena consulta com SQL → QuickSight apresenta os resultados.

O Athena pode consultar arquivos no S3 sem que seja necessário executar um job ETL do Glue antes.

![Os 3 tipos de armazenamento na AWS](/Armazenamento_e_Bancos_de_Dados/images/image1.png)

### Dicas rápidas de prova

- Arquivos e objetos → **S3**
- Disco de uma instância EC2 → **EBS**
- Sistema de arquivos compartilhado → **EFS**
- Banco SQL gerenciado → **RDS**
- SQL compatível com MySQL/PostgreSQL, otimizado pela AWS → **Aurora**
- NoSQL serverless → **DynamoDB**
- Cache para reduzir latência → **ElastiCache**
- SQL diretamente no S3 → **Athena**
- ETL e catálogo de metadados → **Glue**
- Spark e Hadoop → **EMR**
- Data warehouse → **Redshift**
- Dashboards → **QuickSight**
- Migrar dados de bancos → **DMS**
