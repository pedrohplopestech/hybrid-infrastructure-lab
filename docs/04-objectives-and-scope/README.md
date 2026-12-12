# 04 — Objetivos e Escopo (Objectives and Scope)

## 1. Objetivo Geral

Projetar e implementar uma infraestrutura híbrida integrando recursos locais (On-Premises) e serviços hospedados na Amazon Web Services (AWS), proporcionando um ambiente controlado para estudo, experimentação e validação de arquiteturas de infraestrutura corporativa.

O projeto tem como finalidade desenvolver conhecimentos práticos e teóricos em arquitetura de redes, computação em nuvem, virtualização, administração de sistemas operacionais, segurança e gerenciamento centralizado de identidades.

## 2. Objetivos Específicos

O desenvolvimento do laboratório contempla os seguintes objetivos:

- Projetar uma arquitetura de infraestrutura híbrida integrando AWS e ambiente On-Premises.
- Estabelecer conectividade entre os ambientes por meio de uma solução VPN Site-to-Site.
- Planejar e implementar o endereçamento IPv4 e IPv6, considerando a segmentação das redes e a ausência de sobreposição de prefixos.
- Estruturar a arquitetura de DNS para permitir a resolução de nomes entre os ambientes.
- Implementar serviços de Active Directory Domain Services (AD DS) para gerenciamento centralizado de identidades.
- Integrar máquinas virtuais e dispositivos físicos locais ao domínio hospedado na infraestrutura cloud.
- Implementar políticas de gerenciamento centralizado utilizando Group Policy Objects (GPO).
- Aplicar mecanismos de segmentação de rede, controle de acesso e segurança.
- Avaliar custos operacionais e estratégias de otimização dos recursos AWS.

## 3. Escopo do Projeto (In Scope)

O escopo contempla o planejamento, a implantação e a validação dos seguintes componentes:

### 3.1 Infraestrutura Cloud

- Provisionamento de uma Virtual Private Cloud (VPC) na AWS.
- Definição de regiões, zonas de disponibilidade e sub-redes.
- Provisionamento de instâncias computacionais para serviços de infraestrutura.
- Implementação de serviços Windows Server.
- Implantação de Active Directory e DNS.
- Configuração de mecanismos de segurança e controle de acesso.

### 3.2 Infraestrutura On-Premises

- Utilização do Microsoft Hyper-V para virtualização de servidores e estações de trabalho.
- Configuração da infraestrutura de rede local.
- Utilização do MikroTik para roteamento, firewall e conectividade.
- Implementação de redes segmentadas conforme a arquitetura definida.
- Integração de dispositivos físicos e máquinas virtuais ao domínio Active Directory.

### 3.3 Conectividade Híbrida

- Implementação de VPN Site-to-Site utilizando WireGuard.
- Utilização de IPv6 como protocolo de transporte dos endpoints.
- Configuração de endpoint IPv6 na infraestrutura AWS.
- Utilização de IPv6 dinâmico no endpoint local.
- Implementação de atualização dinâmica de registros DNS AAAA.
- Configuração de roteamento entre as redes AWS e On-Premises.
- Validação da comunicação entre os ambientes.

### 3.4 Segurança e Administração

- Gerenciamento centralizado de identidades.
- Aplicação de políticas de grupo (GPO).
- Controle de acesso aos recursos de rede.
- Implementação de regras de firewall.
- Proteção das comunicações entre os ambientes.
- Documentação das configurações e decisões arquiteturais.

## 4. Fora do Escopo do Projeto (Out of Scope)

Para manter o foco na arquitetura proposta, os seguintes itens não fazem parte dos objetivos desta fase:

- Implementação de uma infraestrutura de produção corporativa.
- Garantia de disponibilidade contínua ou SLA empresarial.
- Arquitetura de alta disponibilidade com múltiplas regiões AWS.
- Implementação de um ambiente de disaster recovery empresarial.
- Hospedagem de aplicações comerciais destinadas a usuários externos.
- Aquisição de links dedicados ou contratação de endereço IPv4 público fixo.
- Implementação de soluções avançadas de monitoramento e observabilidade como objetivo principal do projeto.

Esses componentes poderão ser considerados em futuras expansões do laboratório.

## 5. Premissas e Restrições (Assumptions and Constraints)

O planejamento e a implementação deverão considerar as seguintes condições:

### 5.1 Premissas

- A AWS será utilizada como provedora de serviços cloud.
- A infraestrutura local utilizará Microsoft Hyper-V.
- O MikroTik será responsável pelo roteamento da rede local.
- O ambiente doméstico disponibiliza conectividade IPv6 dinâmica.
- A infraestrutura deverá permitir o gerenciamento centralizado de dispositivos locais por meio do Active Directory hospedado na AWS.
- Os recursos cloud serão provisionados priorizando economia e utilização sob demanda.

### 5.2 Restrições

- Recursos computacionais locais limitados a 16 GB de memória RAM.
- Processador Intel Core i5 de 13ª geração.
- Armazenamento local em SSD de 1 TB.
- Ausência de endereço IPv4 público dedicado na conexão residencial.
- Utilização de IPv6 dinâmico na conectividade local.
- Orçamento AWS limitado à utilização econômica dos serviços.

## 6. Entregáveis do Projeto (Project Deliverables)

Ao longo do desenvolvimento, deverão ser produzidos os seguintes entregáveis:

- Documentação de arquitetura de alto nível (HLD).
- Documentação técnica detalhada (LLD).
- Diagramas de topologia e conectividade.
- Plano de endereçamento IP.
- Documentação da arquitetura DNS.
- Registro das decisões arquiteturais (ADR).
- Configurações dos serviços implementados.
- Evidências de testes e validação.
- Estimativa de custos da infraestrutura cloud.

## 7. Critérios de Delimitação

A implementação deverá permanecer alinhada aos objetivos de integração entre infraestrutura local e cloud, gerenciamento centralizado de identidades e conectividade segura.

Expansões que não contribuam diretamente para esses objetivos deverão ser avaliadas separadamente, evitando o aumento desnecessário da complexidade e dos custos operacionais.
