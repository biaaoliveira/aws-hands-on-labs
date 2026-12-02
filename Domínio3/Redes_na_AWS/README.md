# AWS Cloud Practitioner — Domínio 3

## Tecnologia e Serviços de Nuvem — Redes e Conectividade

**Certificação:** AWS Certified Cloud Practitioner (CLF-C02)  
**Peso na prova:** 34%

Neste módulo, abordaremos os principais serviços de rede e conectividade da AWS, incluindo Amazon VPC, segurança de rede, conexões híbridas e infraestrutura global, compreendendo como construir aplicações seguras, escaláveis, altamente disponíveis e com baixa latência.

## **1. Amazon VPC (Virtual Private Cloud)**

Rede virtual privada e isolada logicamente dentro da AWS, na qual podemos configurar endereços IP, sub-redes, rotas e regras de segurança.

### **Endereços IP na AWS**

- **IP privado:** comunicação interna entre recursos.
- **IP público:** comunicação pela internet, quando a configuração de rede permite.
- **Elastic IP:** endereço IPv4 público e estático.
- **CIDR:** representação de um intervalo de endereços IP (ex.: `10.0.0.0/16`).

### **VPC e sub-redes (Subnets)**

Uma VPC pertence a uma região, enquanto cada sub-rede pertence a uma única zona de disponibilidade (AZ).

- **Sub-rede pública:** possui rota direta para um Internet Gateway.
- **Sub-rede privada:** não possui rota direta para um Internet Gateway.

Exemplo de arquitetura com sub-redes públicas e privadas.

![Arquitetura VPC e sub-redes](./images/image1.png)

## **2. Conectividade com a internet**

| Serviço                | Função                                                                                                        |
| ---------------------- | ------------------------------------------------------------------------------------------------------------- |
| Internet Gateway (IGW) | Permite comunicação entre a VPC e a internet.                                                                 |
| NAT Gateway            | Permite que recursos privados iniciem conexões com a internet, sem receber conexões externas não solicitadas. |
| NAT Instance           | Instância EC2 configurada para desempenhar a função de NAT, gerenciada pelo cliente.                          |
| Route Table            | Define para onde o tráfego de rede deve ser direcionado.                                                      |

**Dica de prova:** NAT Gateway é gerenciado pela AWS, enquanto NAT Instance é gerenciada pelo cliente.

## **3. Segurança de rede: NACL x Security Group**

| Característica      | Security Group            | NACL                            |
| ------------------- | ------------------------- | ------------------------------- |
| Nível de proteção   | Recurso/interface de rede | Sub-rede                        |
| Tipo                | Stateful                  | Stateless                       |
| Regras              | Allow                     | Allow e Deny                    |
| Tráfego de resposta | Permitido automaticamente | Precisa de regra correspondente |
| Avaliação           | Todas as regras           | Ordem numérica                  |

**Memorize:**

- Stateful: lembra da conexão.
- Stateless: não lembra da conexão.

![Comparação entre NACL e Security Group](./images/image2.png)


## **4. Recursos adicionais da VPC**

| Serviço         | Finalidade                                                                       |
| --------------- | -------------------------------------------------------------------------------- |
| VPC Flow Logs   | Registra informações sobre o tráfego IP da rede.                                 |
| VPC Peering     | Conecta duas VPCs diretamente por meio de IPs privados.                          |
| VPC Endpoints   | Permite acessar serviços compatíveis sem passar pela internet pública.           |
| AWS PrivateLink | Permite acessar serviços de forma privada, sem precisar conectar redes inteiras. |

**Dica de prova:** VPC Peering não oferece roteamento transitivo.

## **5. Conexões híbridas**

Conectam a infraestrutura local (on-premises) à infraestrutura da AWS.

![Site-to-Site VPN e Direct Connect](./images/image3.png)


| Serviço             | Finalidade                                                          |
| ------------------- | ------------------------------------------------------------------- |
| Site-to-Site VPN    | Conecta a rede corporativa à AWS por uma conexão VPN criptografada. |
| Direct Connect (DX) | Conexão dedicada, com desempenho de rede mais consistente.          |
| AWS Client VPN      | Permite que usuários individuais acessem redes remotamente.         |
| AWS Transit Gateway | Centraliza a conexão entre múltiplas VPCs e redes locais.           |

**Dica de prova:** Direct Connect não oferece criptografia automaticamente por padrão.

## **6. Aplicações globais**

### **Amazon Route 53**

Serviço de DNS gerenciado e altamente disponível. Realiza resolução de nomes de domínio, registro de domínios, roteamento DNS e verificações de integridade.

**Políticas de roteamento:**

| Política          | Finalidade                                                                 |
| ----------------- | -------------------------------------------------------------------------- |
| Simple            | Roteamento simples para recursos.                                          |
| Weighted          | Distribuição de tráfego por pesos.                                         |
| Latency           | Direciona para a região com menor latência estimada.                       |
| Failover          | Direciona para um recurso secundário em caso de falha.                     |
| Geolocation       | Baseado na localização geográfica do usuário.                              |
| Geoproximity      | Baseado na localização dos recursos e usuários, com ajuste de preferência. |
| Multivalue Answer | Retorna múltiplos registros DNS, podendo considerar sua integridade.       |
| IP-based          | Baseado no endereço IP de origem da consulta.                              |

### **Amazon CloudFront**

Rede de entrega de conteúdo (CDN) que utiliza pontos de presença (Edge Locations) para entregar conteúdo com baixa latência.

Pode armazenar conteúdo em cache, reduzindo a necessidade de acessar repetidamente o servidor de origem.

### **Global Accelerator x CloudFront**

![Comparação entre Global Accelerator e CloudFront](./images/image4.png)


| Característica                              | CloudFront              | Global Accelerator                |
| ------------------------------------------- | ----------------------- | --------------------------------- |
| Objetivo                                    | Entrega de conteúdo     | Melhorar conectividade            |
| Cache                                       | Sim                     | Não                               |
| Protocolos                                  | HTTP/HTTPS              | TCP/UDP                           |
| IPs estáticos como característica principal | Não                     | Sim                               |
| Exemplo                                     | Sites, vídeos e imagens | Jogos online e aplicações globais |

## **7. Infraestrutura mais próxima do usuário**

| Recurso         | Finalidade                                                           |
| --------------- | -------------------------------------------------------------------- |
| Edge Locations  | Entrega de conteúdo e serviços de borda com baixa latência.          |
| AWS Outposts    | Leva infraestrutura e serviços AWS ao ambiente físico do cliente.    |
| AWS Local Zones | Disponibiliza recursos AWS próximos a grandes centros urbanos.       |
| AWS Wavelength  | Disponibiliza recursos AWS na borda de redes de telecomunicações 5G. |

## **8. Arquitetura de uma aplicação global**

![Arquitetura de aplicações globais na AWS](./images/image5.png)

## **9. Resumo: qual serviço de rede usar na prova?**

| Necessidade                              | Serviço            |
| ---------------------------------------- | ------------------ |
| Criar uma rede privada                   | Amazon VPC         |
| Conectar recursos à internet             | Internet Gateway   |
| Permitir saída de recursos privados      | NAT Gateway        |
| Proteger uma instância EC2               | Security Group     |
| Proteger uma sub-rede                    | NACL               |
| Monitorar tráfego IP                     | VPC Flow Logs      |
| Conectar duas VPCs                       | VPC Peering        |
| Acessar o S3 sem internet pública        | VPC Endpoint       |
| Acessar serviços de maneira privada      | PrivateLink        |
| Conectar múltiplas redes                 | Transit Gateway    |
| Conectar empresa à AWS pela internet     | Site-to-Site VPN   |
| Conectar empresa à AWS por link dedicado | Direct Connect     |
| Permitir acesso de funcionários remotos  | Client VPN         |
| Gerenciar DNS                            | Route 53           |
| Entregar conteúdo com baixa latência     | CloudFront         |
| Otimizar tráfego global TCP/UDP          | Global Accelerator |
| Ter infraestrutura AWS na empresa        | Outposts           |
| Aproximar computação de centros urbanos  | Local Zones        |
| Executar aplicações próximas à rede 5G   | Wavelength         |
