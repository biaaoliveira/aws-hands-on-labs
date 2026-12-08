
# AWS — Criação de uma VPC e implantação de um servidor Web

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazonaws)
![VPC](https://img.shields.io/badge/Amazon-VPC-8C4FFF)
![EC2](https://img.shields.io/badge/Amazon-EC2-FF9900)
![Linux](https://img.shields.io/badge/Amazon-Linux-FCC624?logo=linux)

## 1. Sobre o laboratório

Este laboratório faz parte dos meus estudos para a certificação AWS Certified Cloud Practitioner (CLF-C02), realizados durante minha formação na Escola da Nuvem.

A atividade consiste na criação de uma infraestrutura de rede personalizada na AWS, utilizando o Amazon VPC, com sub-redes públicas e privadas, tabelas de rotas, componentes de conectividade e regras de segurança.

Ao final, uma instância Amazon EC2 será configurada para hospedar um servidor web acessível pela internet.

- **Certificação:** AWS Certified Cloud Practitioner (CLF-C02)
- **Domínio:** 3 — Tecnologia e Serviços de Nuvem
- **Tópico:** Redes e Conectividade
- **Duração estimada:** 45 minutos
- **Região:** us-west-2 (Oregon)

## 2. Objetivos

- Criar uma Virtual Private Cloud (VPC).
- Configurar sub-redes públicas e privadas.
- Compreender a distribuição de recursos entre zonas de disponibilidade.
- Configurar tabelas de rotas.
- Compreender o funcionamento do Internet Gateway e do NAT Gateway.
- Configurar um Security Group.
- Implantar uma instância Amazon EC2.
- Automatizar a configuração de um servidor web utilizando User Data.
- Validar a conectividade da aplicação pela internet.

![Visualização da Arquitetura](/Domínio3/Redes_na_AWS/labs/Criando_VPC_e_Servidor_Web/images/image2.PNG)

## 3. Serviços e recursos utilizados

| Serviço ou recurso | Finalidade |
|---|---|
| Amazon VPC | Criar uma rede virtual isolada logicamente na AWS. |
| Subnets | Dividir a rede em segmentos públicos e privados. |
| Internet Gateway | Permitir a comunicação entre a VPC e a internet. |
| NAT Gateway | Permitir conexões de saída para a internet a partir de sub-redes privadas. |
| Route Tables | Definir o encaminhamento do tráfego de rede. |
| Security Group | Controlar o tráfego de entrada e saída da instância. |
| Amazon EC2 | Hospedar o servidor web. |
| Amazon Linux 2 | Sistema operacional da instância. |
| Apache HTTP Server | Disponibilizar a aplicação web. |
| Amazon S3 | Disponibilizar os arquivos da aplicação utilizados no laboratório. |
| User Data | Automatizar a configuração inicial da instância EC2. |

## 4. Arquitetura da solução

A arquitetura proposta é composta por uma VPC, quatro sub-redes distribuídas entre duas zonas de disponibilidade, componentes de roteamento e uma instância EC2 hospedando um servidor web em uma sub-rede pública.

![imagem](/Domínio3/Redes_na_AWS/labs/Criando_VPC_e_Servidor_Web/images/image1.PNG)

### Fluxo de comunicação

O acesso ao servidor web ocorre da seguinte maneira:

1. O usuário realiza uma requisição HTTP pela internet.
2. O Internet Gateway permite a comunicação com a VPC.
3. A configuração de roteamento da sub-rede pública permite a conectividade.
4. O Security Group autoriza o tráfego HTTP na porta 80.
5. A instância EC2 recebe a requisição.
6. O servidor Apache disponibiliza a página web.

## 5. Desenvolvimento do laboratório

### 5.1. Criação da VPC

Inicialmente, foi definida uma rede virtual utilizando o Amazon VPC.

A opção **VPC and more** permite criar a VPC juntamente com outros componentes necessários para sua configuração inicial.

| Configuração | Valor |
|---|---|
| Nome | Lab VPC |
| IPv4 CIDR | 10.0.0.0/16 |
| IPv6 CIDR | Não configurado |
| Tenancy | Default |
| Zonas de disponibilidade iniciais | 1 |
| Sub-redes públicas iniciais | 1 |
| Sub-redes privadas iniciais | 1 |
| NAT Gateway | In 1 AZ |
| VPC Endpoints | None |

O bloco CIDR `10.0.0.0/16` define o intervalo de endereços IPv4 privados disponíveis dentro da VPC.

Durante essa etapa, também são criados:

- Internet Gateway;
- NAT Gateway;
- Public Route Table;
- Private Route Table;
- Public Subnet 1;
- Private Subnet 1.

![VPC Criada](/Domínio3/Redes_na_AWS/labs/Criando_VPC_e_Servidor_Web/images/vpc.PNG)

### 5.2. Criação das sub-redes adicionais

Após a criação da VPC, são adicionadas duas novas sub-redes, uma pública e outra privada.

O objetivo é compreender como distribuir recursos entre diferentes zonas de disponibilidade, possibilitando arquiteturas com maior disponibilidade.

A arquitetura prevê a seguinte distribuição:

| Sub-rede | Bloco CIDR | Tipo | AZ planejada |
|---|---|---|---|
| Public Subnet 1 | 10.0.0.0/24 | Pública | AZ 1 |
| Private Subnet 1 | 10.0.1.0/24 | Privada | AZ 1 |
| Public Subnet 2 | 10.0.2.0/24 | Pública | AZ 2 |
| Private Subnet 2 | 10.0.3.0/24 | Privada | AZ 2 |

Na criação das sub-redes adicionais, o laboratório utiliza a opção `No preference` para a zona de disponibilidade. É necessário conferir a distribuição efetiva das sub-redes no console.

Cada sub-rede possui seu próprio intervalo de endereços IP e está inteiramente localizada em uma única zona de disponibilidade.

![Sub-redes](/Domínio3/Redes_na_AWS/labs/Criando_VPC_e_Servidor_Web/images/Sub-redes.PNG)

### 5.3. Configuração das tabelas de rotas

As tabelas de rotas determinam para onde o tráfego de rede deve ser encaminhado.

Nesta etapa, as novas sub-redes são associadas às respectivas tabelas de rotas.

#### Public Route Table

Responsável pelo roteamento das sub-redes públicas.

**Sub-redes associadas:**

- Public Subnet 1
- Public Subnet 2

| Destino | Target |
|---|---|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | Internet Gateway |

A rota `0.0.0.0/0` direcionada ao Internet Gateway caracteriza essas sub-redes como públicas.

![Public Route Table](/Domínio3/Redes_na_AWS/labs/Criando_VPC_e_Servidor_Web/images/Public_Route_Table.PNG)

#### Private Route Table

Responsável pelo roteamento das sub-redes privadas.

**Sub-redes associadas:**

- Private Subnet 1
- Private Subnet 2

| Destino | Target |
|---|---|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | NAT Gateway |

O NAT Gateway permite que recursos nas sub-redes privadas iniciem conexões com a internet sem permitir conexões externas não solicitadas por meio dele.

![Private Route Table](/Domínio3/Redes_na_AWS/labs/Criando_VPC_e_Servidor_Web/images/Private_Route_Table.PNG)

### 5.4. Criação do Security Group

O Security Group funciona como um firewall virtual, controlando o tráfego de entrada e saída dos recursos associados.

Para permitir o acesso ao servidor web, é criado um Security Group com as seguintes configurações:

| Configuração | Valor |
|---|---|
| Nome | Web Security Group |
| Descrição | Enable HTTP access |
| VPC | Lab VPC |

#### Regra de entrada (Inbound Rule)

| Tipo | Protocolo | Porta | Origem |
|---|---|---|---|
| HTTP | TCP | 80 | 0.0.0.0/0 |

Essa regra permite que usuários externos acessem o servidor web utilizando o protocolo HTTP.

A liberação da porta 80 para qualquer endereço IPv4 é utilizada especificamente para a finalidade deste laboratório.

![Security Group](/Domínio3/Redes_na_AWS/labs/Criando_VPC_e_Servidor_Web/images/Security_Group.PNG)

### 5.5. Implantação da instância EC2

Com a infraestrutura de rede configurada, é criada uma instância Amazon EC2 para hospedar o servidor web.

| Configuração | Valor |
|---|---|
| Nome | Web Server 1 |
| AMI | Amazon Linux 2 AMI (HVM) |
| Tipo de instância | t3.micro |
| Key Pair | vockey |
| VPC | Lab VPC |
| Sub-rede | Public Subnet 2 |
| IP público automático | Habilitado |
| Security Group | Web Security Group |

A instância é implantada em uma sub-rede pública para permitir que o servidor web seja acessado pela internet.


### 5.6. Configuração do servidor web com User Data

O recurso **User Data** permite executar scripts automaticamente durante a inicialização da instância EC2.

Neste laboratório, o script disponibilizado pelo curso é responsável por:

1. Instalar o servidor Apache, MySQL e PHP.
2. Baixar os arquivos da aplicação disponibilizados no Amazon S3.
3. Extrair os arquivos para o diretório do servidor web.
4. Configurar o Apache para iniciar automaticamente.
5. Iniciar o serviço Apache.

#### Principais comandos utilizados

| Comando | Finalidade |
|---|---|
| yum install | Instalar os pacotes necessários. |
| wget | Baixar os arquivos da aplicação. |
| unzip | Extrair os arquivos compactados. |
| chkconfig httpd on | Habilitar a inicialização automática do Apache. |
| service httpd start | Iniciar o servidor web. |

A utilização do User Data elimina a necessidade de acessar manualmente a instância para realizar essas configurações iniciais.

## 6. Validação da infraestrutura

Após a inicialização da instância EC2, é necessário verificar:

- Estado da instância: Running.
- Status checks: 2/2 checks passed.
- Associação com a VPC correta.
- Associação com a sub-rede pública.
- Existência de um endereço IPv4 público.
- Associação com o Web Security Group.

![EC2](/Domínio3/Redes_na_AWS/labs/Criando_VPC_e_Servidor_Web/images/ec2.PNG/)

### 6.1. Teste de conectividade

Para validar o funcionamento do servidor web:

1. Acessar os detalhes da instância EC2.
2. Copiar o endereço Public IPv4 DNS.
3. Acessar o endereço pelo navegador utilizando HTTP.
4. Verificar se a página web é exibida corretamente.

A exibição da página confirma o funcionamento da comunicação entre a internet e o servidor web.

![Aplicação Funcionando](/Domínio3/Redes_na_AWS/labs/Criando_VPC_e_Servidor_Web/images/aplicacao.PNG)

## 7. Arquitetura final

A infraestrutura prevista ao final do laboratório é composta por:

- 1 Amazon VPC;
- 2 zonas de disponibilidade;
- 2 sub-redes públicas;
- 2 sub-redes privadas;
- 2 tabelas de rotas utilizadas pelas sub-redes;
- 1 Internet Gateway;
- 1 NAT Gateway;
- 1 Security Group personalizado;
- 1 instância Amazon EC2;
- 1 servidor web Apache.

## 8. Conhecimentos desenvolvidos

Este laboratório permite consolidar os seguintes conceitos:

### Isolamento de rede

A VPC permite criar um ambiente de rede isolado logicamente dos demais ambientes na AWS.

### Segmentação de rede

As sub-redes permitem organizar os recursos de acordo com suas necessidades de conectividade e segurança.

### Roteamento

As tabelas de rotas determinam o encaminhamento do tráfego e, em conjunto com o Internet Gateway, caracterizam as sub-redes públicas e privadas.

### Segurança

Os Security Groups permitem controlar quais conexões são autorizadas nos recursos associados.

### Disponibilidade

A distribuição de sub-redes entre diferentes zonas de disponibilidade permite preparar a infraestrutura para arquiteturas de alta disponibilidade.

Entretanto, neste laboratório, a aplicação possui apenas uma instância EC2 e um NAT Gateway, portanto ainda não apresenta alta disponibilidade completa.

### Automação

O User Data permite automatizar a instalação e configuração de aplicações durante a inicialização de instâncias EC2.

## 9. Possíveis melhorias

Em um ambiente de produção, a arquitetura poderia ser aprimorada com:

- Application Load Balancer;
- EC2 Auto Scaling;
- Instâncias EC2 em múltiplas zonas de disponibilidade;
- Servidores de aplicação em sub-redes privadas;
- NAT Gateway por zona de disponibilidade, quando necessário;
- HTTPS com AWS Certificate Manager;
- Monitoramento com Amazon CloudWatch;
- Infraestrutura como código utilizando AWS CloudFormation.

Esses recursos representam possibilidades de evolução e não fazem parte da implementação original deste laboratório.

## 10. Conclusão

Este laboratório demonstra como os serviços de rede, segurança e computação da AWS trabalham em conjunto para disponibilizar uma aplicação web.

A atividade permite compreender, na prática, a relação entre VPC, sub-redes, tabelas de rotas, gateways, Security Groups e instâncias EC2, consolidando conhecimentos importantes para a certificação AWS Cloud Practitioner.

## 11. Referências

- [Amazon VPC](https://aws.amazon.com/vpc/)
- [Amazon EC2](https://aws.amazon.com/ec2/)
- [Documentação do Amazon VPC](https://docs.aws.amazon.com/vpc/)
- [Documentação do Amazon EC2](https://docs.aws.amazon.com/ec2/)

---