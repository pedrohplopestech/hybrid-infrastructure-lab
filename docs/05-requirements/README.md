# 05 — Requisitos (Requirements)

## 1. Introdução

Esta seção estabelece os requisitos funcionais e não funcionais do Hybrid Infrastructure Lab, definindo as capacidades esperadas da infraestrutura e as condições técnicas que deverão orientar seu desenvolvimento.

Os requisitos servirão como referência para as decisões arquiteturais, implementação dos serviços e validação do ambiente híbrido.

## 2. Requisitos Funcionais (Functional Requirements)

Os requisitos funcionais descrevem os serviços e funcionalidades que a infraestrutura deverá disponibilizar.

### 2.1 Infraestrutura Cloud

| ID | Requisito |
|---|---|
| FR-001 | Provisionar uma Virtual Private Cloud (VPC) na AWS. |
| FR-002 | Criar e configurar sub-redes públicas e privadas. |
| FR-003 | Provisionar instâncias EC2 para hospedagem dos serviços de infraestrutura. |
| FR-004 | Implementar Windows Server no ambiente AWS. |
| FR-005 | Implementar Active Directory Domain Services (AD DS). |
| FR-006 | Disponibilizar serviço DNS para resolução de nomes no ambiente híbrido. |

### 2.2 Infraestrutura On-Premises

| ID | Requisito |
|---|---|
| FR-007 | Utilizar Microsoft Hyper-V para hospedagem das máquinas virtuais locais. |
| FR-008 | Utilizar MikroTik para roteamento e controle de tráfego da rede local. |
| FR-009 | Disponibilizar máquinas virtuais para representar estações e servidores de uma infraestrutura corporativa. |
| FR-010 | Permitir a integração de dispositivos físicos e virtuais locais ao domínio Active Directory. |

### 2.3 Conectividade Híbrida

| ID | Requisito |
|---|---|
| FR-011 | Implementar conectividade VPN Site-to-Site utilizando WireGuard. |
| FR-012 | Utilizar IPv6 como protocolo de transporte dos endpoints WireGuard. |
| FR-013 | Configurar endpoint WireGuard na infraestrutura AWS com endereço IPv6 global estável. |
| FR-014 | Permitir que o endpoint local utilize endereço IPv6 dinâmico. |
| FR-015 | Implementar mecanismo de atualização dinâmica do registro DNS AAAA do endpoint local. |
| FR-016 | Configurar roteamento entre as redes AWS e On-Premises. |
| FR-017 | Permitir comunicação entre os serviços e dispositivos das duas infraestruturas por meio do túnel VPN. |

### 2.4 Administração e Serviços de Diretório

| ID | Requisito |
|---|---|
| FR-018 | Implementar gerenciamento centralizado de identidades utilizando Active Directory. |
| FR-019 | Permitir autenticação de dispositivos locais no domínio hospedado na AWS. |
| FR-020 | Implementar políticas de gerenciamento centralizado utilizando Group Policy Objects (GPO). |
| FR-021 | Permitir resolução DNS dos serviços necessários à autenticação e comunicação entre os ambientes. |

## 3. Requisitos Não Funcionais (Non-Functional Requirements)

Os requisitos não funcionais estabelecem características de qualidade, segurança, desempenho e operação da infraestrutura.

### 3.1 Segurança

| ID | Requisito |
|---|---|
| NFR-001 | Utilizar criptografia nas comunicações estabelecidas pelo túnel WireGuard. |
| NFR-002 | Restringir o acesso aos serviços cloud por meio de controles de rede e permissões. |
| NFR-003 | Aplicar regras de firewall para controlar o tráfego entre os ambientes. |
| NFR-004 | Proteger credenciais, chaves privadas e informações sensíveis da infraestrutura. |

### 3.2 Conectividade e Disponibilidade

| ID | Requisito |
|---|---|
| NFR-005 | Manter a conectividade entre os ambientes condicionada à disponibilidade dos respectivos links de Internet e endpoints. |
| NFR-006 | Permitir a recuperação da conexão VPN após interrupções de conectividade. |
| NFR-007 | Garantir consistência entre o endereçamento IP, DNS e roteamento dos ambientes. |

### 3.3 Desempenho e Capacidade

| ID | Requisito |
|---|---|
| NFR-008 | Dimensionar os recursos cloud considerando as limitações computacionais e necessidades dos serviços. |
| NFR-009 | Considerar as limitações de processamento, memória e armazenamento da infraestrutura local. |
| NFR-010 | Permitir a comunicação entre os ambientes sem introduzir complexidade desnecessária no roteamento. |

### 3.4 Custos e Operação

| ID | Requisito |
|---|---|
| NFR-011 | Minimizar os custos operacionais da infraestrutura AWS. |
| NFR-012 | Permitir o desligamento controlado de recursos computacionais quando não estiverem em utilização. |
| NFR-013 | Considerar custos de processamento, armazenamento, endereçamento IP e transferência de dados. |

## 4. Restrições Técnicas (Technical Constraints)

O desenvolvimento deverá respeitar as seguintes limitações:

| ID | Restrição |
|---|---|
| TC-001 | Infraestrutura local com 16 GB de memória RAM. |
| TC-002 | Processador Intel Core i5 de 13ª geração. |
| TC-003 | Armazenamento local em SSD de 1 TB. |
| TC-004 | Ausência de endereço IPv4 público dedicado na conexão residencial. |
| TC-005 | Utilização de IPv6 dinâmico na conectividade local. |
| TC-006 | Orçamento AWS limitado à utilização econômica dos serviços. |

## 5. Premissas de Implementação (Implementation Assumptions)

- A AWS será utilizada como provedora de infraestrutura cloud.
- O WireGuard será a solução de VPN adotada.
- O IPv6 será utilizado no transporte dos endpoints da VPN.
- O MikroTik será responsável pelo endpoint local da VPN.
- A infraestrutura cloud disponibilizará o endpoint remoto da VPN.
- O Active Directory será hospedado em uma instância Windows Server na AWS.
- O ambiente local utilizará Hyper-V para virtualização.

## 6. Considerações

Os requisitos definidos nesta seção servirão como referência para o desenvolvimento das próximas etapas arquiteturais.

A definição dos mecanismos de endereçamento, DNS, roteamento, segurança e conectividade será detalhada nas respectivas seções deste documento.

Os requisitos também servirão de base para a elaboração dos testes de aceitação da infraestrutura.
