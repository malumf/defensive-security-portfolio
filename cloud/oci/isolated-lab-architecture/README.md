# OCI Lab — Network Architecture

Laboratório de estudos em Oracle Cloud Infrastructure (OCI), planejado para explorar segmentação de rede e comunicação entre instâncias em sub-redes distintas.

## Contexto

A ideia inicial era executar o laboratório localmente usando Oracle VirtualBox. Devido a limitações de virtualização no hardware disponível na época, o ambiente foi transferido para a Oracle Cloud Infrastructure.

O laboratório foi planejado na região de São Paulo (`sa-saopaulo-1`), utilizando uma Virtual Cloud Network (VCN).

## Arquitetura

A topologia descrita nas anotações é composta pelos seguintes elementos:

| Componente | Descrição |
|---|---|
| VCN | Rede virtual com bloco `10.0.0.0/16` |
| Sub-rede pública | Sub-rede destinada à instância com acesso externo |
| Sub-rede privada | Sub-rede destinada à máquina-alvo |
| Jump box | Instância Ubuntu Server 24.04 na sub-rede pública |
| Máquina-alvo | Instância Ubuntu Server 18.04 na sub-rede privada |
| Container | Docker com `vsftpd 2.3.4` |

### Diagrama

![OCI lab network architecture](./Lab.drawio.png)

### Instâncias

**Jump box**
- Sistema operacional: Ubuntu Server 24.04.
- Tipo de instância registrado: `VM.Standard.E2.1.Micro`.
- Posicionada na sub-rede pública.
- Ferramentas mencionadas: Nmap e Metasploit Framework.
- Utilizada como ponto de acesso ao ambiente.

**Máquina-alvo**
- Sistema operacional registrado: Ubuntu Server 18.04.
- Tipo de instância registrado: `VM.Standard.E2.1.Micro`.
- Posicionada na sub-rede privada.
- Sem endereço IP público.
- Serviço FTP legado `vsftpd 2.3.4`, executado em um container Docker.

## Configuração de rede

A arquitetura utilizava Security Lists para controlar o tráfego entre os componentes.

As regras descritas nas anotações incluíam:
- Acesso SSH à instância pública.
- Comunicação interna entre as sub-redes para os testes do laboratório.
- Máquina-alvo sem exposição direta por endereço IP público.

## Implementação registrada

O processo documentado foi dividido em etapas:

1. Diagnóstico das limitações de virtualização do ambiente local.
2. Criação da VCN e das sub-redes na OCI.
3. Provisionamento das instâncias Ubuntu.
4. Preparação do container com `vsftpd 2.3.4`.
5. Configuração da instância utilizada como jump box.
6. Testes de conectividade e reconhecimento de portas.

As anotações originais mencionam dificuldades de compilação do serviço legado em um sistema mais recente e a criação de uma imagem Docker baseada em Debian 7 como alternativa.

## Observações

O documento original registra testes de conectividade e identificação de serviços nas instâncias. Os resultados são mantidos como histórico do laboratório, não como uma validação atual da infraestrutura.

O ambiente utiliza software legado e vulnerável. Sua execução deve permanecer restrita a um laboratório isolado e controlado.

---

## English

A study lab in Oracle Cloud Infrastructure (OCI), designed to explore network segmentation and communication between instances in separate subnets.

### Context

The initial plan was to run the lab locally using Oracle VirtualBox. Due to hardware virtualization limitations at the time, the environment was moved to OCI.

The documented architecture used the São Paulo region (`sa-saopaulo-1`) and a Virtual Cloud Network (VCN).

### Architecture

The original notes describe the following components:

| Component | Description |
|---|---|
| VCN | Virtual network using `10.0.0.0/16` |
| Public subnet | Subnet for the externally accessible instance |
| Private subnet | Subnet for the target machine |
| Jump box | Ubuntu Server 24.04 instance in the public subnet |
| Target machine | Ubuntu Server 18.04 instance in the private subnet |
| Container | Docker container running `vsftpd 2.3.4` |

### Network configuration

Security Lists were used to control traffic between the components. The documented rules included SSH access to the public instance and internal communication between subnets for lab exercises.

The target machine was configured without a public IP address.

### Implementation notes

The original implementation notes describe VCN and subnet creation, instance provisioning, preparation of the legacy FTP service in Docker, jump box configuration, and connectivity and port-scanning tests.

The recorded results are historical notes, not a current validation of the infrastructure.

The lab includes legacy vulnerable software and should only be run in an isolated, controlled environment.