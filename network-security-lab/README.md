# Network Security Lab

Laboratório virtual open source para estudos práticos de **redes de computadores**, **segurança da informação** e **engenharia de sistemas seguros**.

O objetivo deste projeto é criar um ambiente de laboratório profissional, isolado, reproduzível e baseado exclusivamente em tecnologias open source, permitindo a realização de experimentos práticos relacionados aos principais conceitos apresentados em livros, cursos e certificações da área de redes e segurança.

---

# Objetivos do projeto

Este laboratório tem como objetivos:

* estudar protocolos e arquiteturas de redes;
* compreender o funcionamento interno da pilha TCP/IP;
* realizar análises práticas utilizando captura e inspeção de tráfego;
* criar ambientes seguros para testes de segurança;
* reproduzir cenários reais de infraestrutura;
* praticar administração de sistemas Linux;
* desenvolver automações utilizando código e infraestrutura como código;
* disponibilizar um ambiente reproduzível para estudantes e profissionais.

---

# Referências principais

Este laboratório é baseado principalmente nos conceitos apresentados nas seguintes obras:

## Computer Networking: A Top-Down Approach (9th Edition)

Autores:

* James F. Kurose
* Keith W. Ross

Principais temas abordados:

* camada de aplicação;
* HTTP;
* DNS;
* SMTP;
* transporte TCP/UDP;
* controle de congestionamento;
* camada de rede;
* roteamento;
* IPv4 e IPv6;
* camada de enlace;
* redes sem fio;
* segurança de redes.

---

## Security Engineering: A Guide to Building Dependable Distributed Systems (3rd Edition)

Autor:

* Ross Anderson

Principais temas abordados:

* princípios de segurança;
* autenticação;
* autorização;
* criptografia;
* sistemas distribuídos seguros;
* controle de acesso;
* segurança de aplicações;
* engenharia de sistemas confiáveis.

---

# Arquitetura do laboratório

O laboratório será construído utilizando uma arquitetura híbrida composta por:

* máquinas virtuais;
* containers;
* emulação de redes;
* automação;
* monitoramento;
* ferramentas de análise e segurança.

Arquitetura prevista:

```
Ubuntu (Host)

├── KVM/QEMU
│   ├── Servidores Linux
│   ├── Clientes Linux
│   ├── Máquinas de testes
│   └── Appliances virtuais

├── Docker / Podman
│   ├── Serviços de rede
│   ├── Aplicações web
│   ├── Bancos de dados
│   └── Ferramentas auxiliares

├── Containerlab / GNS3
│   ├── Topologias de rede
│   ├── Roteamento
│   ├── Switching
│   └── Protocolos avançados

└── Ferramentas de análise e segurança
    ├── Wireshark
    ├── Tcpdump
    ├── Nmap
    ├── Scapy
    ├── Suricata
    ├── Zeek
    └── Wazuh
```

---

# Tecnologias utilizadas

## Sistema operacional

* Ubuntu 

## Virtualização

* KVM
* QEMU
* libvirt
* virt-manager

## Containers

* Docker
* Podman

## Redes

* GNS3
* Containerlab
* FRRouting
* Open vSwitch

## Automação

* Ansible
* Python
* Bash

## Análise de redes

* Wireshark
* tcpdump
* iperf3
* Scapy

## Segurança

* Nmap
* Metasploit Framework
* Suricata
* Zeek
* Wazuh
* OpenVAS

---

# Requisitos mínimos

Para executar este laboratório recomenda-se:

## Hardware

* Processador com suporte a virtualização:

  * Intel VT-x
  * AMD-V

* Memória RAM:

  * mínimo: 16 GB
  * recomendado: 32 GB

* Armazenamento:

  * mínimo: 50 GB livres
  * recomendado: SSD

## Software

* Distribuição Linux compatível
* Python 3
* Git
* Virtualização habilitada na BIOS/UEFI

---

# Estrutura do projeto

A organização do laboratório segue uma separação por responsabilidade:

```
network-security-lab/

├── labs/
│   ├── networking/
│   ├── security-engineering/
│   ├── python/
│   └── automation/
│
├── infrastructure/
│   ├── kvm/
│   ├── docker/
│   ├── containerlab/
│   └── gns3/
│
├── config/
│   ├── network/
│   ├── security/
│   └── services/
│
├── ansible/
├── docker/
├── containerlab/
├── gns3/
├── python/
├── scripts/
├── templates/
├── requirements/
├── tests/
├── docs/
├── videos/
├── captures/
├── backups/
└── images/
```

---

# Organização dos laboratórios

Cada laboratório será independente e conterá:

* documentação;
* diagramas;
* arquivos de configuração;
* scripts de automação;
* procedimentos de execução;
* resultados esperados.

Exemplo:

```
labs/networking/dns/

├── README.md
├── topology/
├── configs/
├── scripts/
└── captures/
```

---

# Documentação

A documentação completa ficará organizada em:

```
docs/

├── installation.md
├── architecture.md
├── troubleshooting.md
└── labs/
```

---

# Reprodutibilidade

Um dos principais objetivos do projeto é permitir que qualquer estudante consiga reconstruir o ambiente.

Para isso serão utilizados:

* Git para controle de versão;
* Ansible para automação;
* Docker/Podman para serviços;
* arquivos de configuração versionados;
* scripts de instalação;
* documentação detalhada.

---

# Como utilizar

O processo de utilização seguirá:

1. Clonar o repositório:

```bash
git clone <repository-url>
```

2. Instalar dependências:

```bash
./scripts/install.sh
```

3. Escolher um laboratório:

```bash
cd labs/networking
```

4. Executar os procedimentos descritos na documentação.

---

# Conteúdo em vídeo

Este projeto será utilizado como base para uma série de aulas práticas.

Os vídeos abordarão:

* fundamentos de redes;
* protocolos TCP/IP;
* administração Linux;
* virtualização;
* containers;
* segurança ofensiva;
* segurança defensiva;
* automação;
* engenharia de sistemas seguros.

---

# Licença

Este projeto utiliza licença MIT.

Consulte o arquivo:

```
LICENSE
```

para mais informações.

---

# Status do projeto

🚧 Em desenvolvimento.

A infraestrutura será construída progressivamente, com cada etapa documentada e versionada.

