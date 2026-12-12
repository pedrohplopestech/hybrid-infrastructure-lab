# 03 — Visão Geral do Projeto (Project Overview)

## 1. Contextualização

O Hybrid Infrastructure Lab consiste no desenvolvimento de um ambiente experimental de infraestrutura híbrida, integrando recursos computacionais locais (On-Premises) com serviços de computação em nuvem disponibilizados pela Amazon Web Services (AWS).

O projeto busca reproduzir características de uma infraestrutura corporativa, permitindo explorar cenários de integração entre ambientes locais e cloud, administração centralizada de sistemas, comunicação entre redes distintas e gerenciamento de serviços de infraestrutura.

A iniciativa também tem como finalidade aprofundar conhecimentos em arquitetura de infraestrutura, administração de sistemas operacionais, engenharia de redes e computação em nuvem.

## 2. Ambiente Tecnológico

A infraestrutura será composta por dois ambientes principais:

### 2.1 Ambiente On-Premises

O ambiente local será responsável por hospedar as máquinas virtuais que representarão os dispositivos e sistemas de uma infraestrutura corporativa.

A virtualização será realizada por meio do Microsoft Hyper-V, utilizando os seguintes recursos computacionais disponíveis:

| Recurso | Especificação |
|---|---|
| Hipervisor | Microsoft Hyper-V |
| Processador | Intel Core i5 — 13ª geração |
| Memória RAM | 16 GB |
| Armazenamento | SSD de 1 TB |
| Roteador | MikroTik |
| Máquinas virtuais | 4 instâncias planejadas |

O MikroTik será responsável pelas funções de roteamento, firewall e conectividade entre a rede local e o ambiente cloud.

### 2.2 Ambiente Cloud

A infraestrutura em nuvem será hospedada na Amazon Web Services (AWS), utilizando uma Virtual Private Cloud (VPC) para organizar e isolar logicamente os recursos de rede do projeto.

O ambiente cloud deverá hospedar os serviços centrais da infraestrutura, incluindo o servidor Windows responsável pelos serviços de Active Directory Domain Services (AD DS) e DNS.

O provisionamento dos recursos deverá considerar o menor custo operacional possível, priorizando a utilização econômica dos serviços e o desligamento dos recursos computacionais quando não estiverem em uso.

## 3. Integração entre os Ambientes

A comunicação entre a infraestrutura local e a AWS será estabelecida por meio de uma conexão VPN entre os dois ambientes.

A proposta arquitetural contempla o estabelecimento de conectividade privada entre as redes, permitindo que máquinas virtuais locais acessem os serviços hospedados na AWS.

A estratégia de conectividade deverá considerar as características do acesso à Internet disponível no ambiente local, incluindo a utilização de IPv6 dinâmico e a ausência de endereço IPv4 público dedicado.

A solução VPN será definida após avaliação de compatibilidade técnica, requisitos de conectividade, segurança e custos operacionais.

## 4. Serviços e Funcionalidades

O laboratório deverá contemplar os seguintes serviços e funcionalidades:

- Virtualização de servidores e estações de trabalho utilizando Hyper-V.
- Infraestrutura de rede local gerenciada por MikroTik.
- Conectividade entre ambiente On-Premises e AWS.
- Gerenciamento centralizado de identidades utilizando Active Directory.
- Resolução de nomes por meio de serviços DNS.
- Comunicação entre redes utilizando roteamento e VPN.
- Aplicação de políticas de gerenciamento por meio de Group Policy Objects (GPO).
- Administração de recursos distribuídos entre ambientes locais e cloud.

## 5. Premissas Tecnológicas

O desenvolvimento da infraestrutura deverá considerar as seguintes premissas:

- AWS será o provedor de nuvem utilizado no projeto.
- Hyper-V será a plataforma de virtualização local.
- MikroTik será utilizado como equipamento de borda da infraestrutura local.
- A conectividade híbrida será baseada em uma solução VPN.
- O planejamento de rede deverá contemplar IPv6 e as limitações relacionadas à conectividade IPv4 existente.
- Os serviços de diretório serão centralizados no ambiente cloud.
- O dimensionamento dos recursos deverá respeitar as limitações computacionais disponíveis e o orçamento estabelecido.

## 6. Limitações e Considerações

A arquitetura deverá considerar as limitações de processamento e memória do ambiente local, bem como os custos associados à utilização dos serviços AWS.

A conectividade também representa um aspecto importante do projeto, uma vez que a infraestrutura local utiliza IPv6 dinâmico e não dispõe de IPv4 público dedicado.

Essas características deverão ser consideradas durante a definição da estratégia de VPN, roteamento e resolução DNS.

Os detalhes de implementação e as decisões técnicas serão desenvolvidos nas respectivas seções deste documento.
