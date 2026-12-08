# iptables — Basic Firewall Rules

Anotações sobre uma configuração de firewall Linux utilizando `iptables` em uma instância Ubuntu na Oracle Cloud Infrastructure (OCI).

O exercício explorou políticas padrão das chains, filtragem de tráfego de entrada e restrição de acesso SSH por endereço IP de origem.

## Configuração

A configuração registrada utilizava as seguintes políticas:

| Chain | Política |
|---|---|
| INPUT | DROP |
| FORWARD | DROP |
| OUTPUT | ACCEPT |

As regras de entrada documentadas eram:

```bash
# SSH: permitir somente a origem autorizada
-A INPUT -s <authorized-source-ip>/32 -p tcp --dport 22 -j ACCEPT

# HTTP
-A INPUT -p tcp --dport 80 -j ACCEPT

# HTTPS
-A INPUT -p tcp --dport 443 -j ACCEPT

# Loopback
-A INPUT -i lo -j ACCEPT
```

O endereço de origem foi substituído por um placeholder para não expor o IP utilizado originalmente.

O arquivo [`ip-tables-atual.txt`](./ip-tables-atual.txt) contém o registro da configuração salva durante o exercício.

## O que as regras fazem

**INPUT — DROP**

Descarta pacotes de entrada que não correspondam a uma regra de aceitação.

**FORWARD — DROP**

Descarta tráfego encaminhado pelo host.

**OUTPUT — ACCEPT**

Permite tráfego de saída.

**SSH — porta 22**

Restringe o acesso SSH à origem especificada na regra.

**HTTP e HTTPS — portas 80 e 443**

Permite conexões TCP destinadas aos serviços web nessas portas.

**Loopback**

Permite tráfego pela interface local `lo`.

## Verificação registrada

As anotações originais incluem uma saída de `iptables -L -n -v`, com contadores de pacotes e bytes associados às regras.

Também registram tentativas de conexão SSH a partir de uma origem autorizada e de outra não autorizada.

Esses registros fazem parte do histórico do exercício. Não representam uma auditoria completa das regras ou de todas as condições de tráfego do servidor.

## Pontos de atenção

- Restringir a origem SSH reduz a superfície de exposição, mas não substitui autenticação forte ou outras medidas de proteção.
- Políticas `DROP` exigem cuidado para não bloquear tráfego necessário ao funcionamento do sistema.
- Regras de firewall devem considerar também tráfego de retorno, serviços locais e necessidades específicas da máquina.
- A configuração documentada não inclui, por si só, logging ou rate limiting.

## Referência

- [Arquivo de configuração](./ip-tables-atual.txt)

Data registrada nas anotações originais: 22 de setembro de 2025.

---

## English

Notes on a Linux firewall configuration using `iptables` on an Ubuntu instance in Oracle Cloud Infrastructure (OCI).

The exercise covered default chain policies, inbound traffic filtering, and SSH access restrictions based on source IP address.

### Configuration

The recorded configuration used the following default policies:

| Chain | Policy |
|---|---|
| INPUT | DROP |
| FORWARD | DROP |
| OUTPUT | ACCEPT |

The documented inbound rules allowed SSH from a specified source IP, HTTP and HTTPS traffic, and loopback communication.

The original source IP has been replaced with a placeholder.

### Rule behavior

- **INPUT — DROP:** Drops incoming packets that do not match an accepting rule.
- **FORWARD — DROP:** Drops traffic routed through the host.
- **OUTPUT — ACCEPT:** Allows outgoing traffic.
- **SSH — port 22:** Restricts SSH access to the specified source.
- **HTTP/HTTPS — ports 80 and 443:** Allows TCP connections to web services on those ports.
- **Loopback:** Allows local traffic through interface `lo`.

### Recorded verification

The original notes include `iptables -L -n -v` output with packet and byte counters, as well as SSH connection attempts from authorized and unauthorized source addresses.

These are historical exercise records, not a complete firewall audit.

### Notes

Restricting SSH by source IP reduces service exposure, but does not replace strong authentication or other security controls. Firewall policies must also account for return traffic and the system's operational requirements.

See [`ip-tables-atual.txt`](./ip-tables-atual.txt) for the saved configuration.

Original implementation date: September 22, 2025.