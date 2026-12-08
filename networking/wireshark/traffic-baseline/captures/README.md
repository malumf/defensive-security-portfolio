# Traffic Captures — Wireshark

## PT-BR

Este diretório reúne arquivos `.pcapng` produzidos durante os experimentos de análise de tráfego de rede. As capturas registram diferentes cenários de navegação e comunicação, com e sem VPN.

### Arquivos

| Arquivo | Cenário documentado |
|---|---|
| `g1semvpn.pcapng` | Acesso ao G1 sem VPN |
| `youtubesemvpn.pcapng` | Acesso ao YouTube sem VPN |
| `discordsemvpn.pcapng` | Chamada de voz no Discord sem VPN |
| `g1comvpn.pcapng` | Acesso ao G1 com Riseup VPN |
| `discordcomvpn.pcapng` | Chamada de voz no Discord com Riseup VPN |

### Como abrir

1. Abra o Wireshark.
2. Acesse **File > Open**.
3. Selecione um arquivo `.pcapng`.
4. Utilize filtros de exibição para examinar protocolos e endereços.

Exemplos de filtros:

- `tcp` — pacotes TCP.
- `udp` — pacotes UDP.
- `tls` — tráfego TLS.
- `ip.addr == X.X.X.X` — tráfego relacionado a um endereço IPv4.

### Observações

- As capturas foram mantidas como material de estudo dos experimentos.
- Antes de redistribuir os arquivos, verifique se contêm endereços IP, identificadores, hostnames ou outros dados de terceiros.
- A análise de tráfego de terceiros deve ocorrer somente com autorização.

---

## EN-US

This directory contains `.pcapng` files collected during network traffic analysis experiments. The captures represent different browsing and communication scenarios, with and without a VPN.

### Files

| File | Documented scenario |
|---|---|
| `g1semvpn.pcapng` | Accessing G1 without a VPN |
| `youtubesemvpn.pcapng` | Accessing YouTube without a VPN |
| `discordsemvpn.pcapng` | Discord voice call without a VPN |
| `g1comvpn.pcapng` | Accessing G1 with Riseup VPN |
| `discordcomvpn.pcapng` | Discord voice call with Riseup VPN |

### Opening the captures

1. Open Wireshark.
2. Select **File > Open**.
3. Choose a `.pcapng` file.
4. Use display filters to inspect protocols and addresses.

Filter examples:

- `tcp` — TCP packets.
- `udp` — UDP packets.
- `tls` — TLS traffic.
- `ip.addr == X.X.X.X` — traffic associated with an IPv4 address.

### Notes

- These captures are preserved as study material from the experiments.
- Before sharing them, check for IP addresses, identifiers, hostnames, or other third-party data.
- Third-party traffic analysis should only be performed with authorization.