# Wireshark — Packet Analysis

Análise de uma captura de tráfego de rede (`PCAP`) utilizando Wireshark, com foco na identificação de protocolos e inspeção de uma sessão Telnet.

## Contexto

O exercício começou com a observação de consultas DNS consideradas incomuns e retransmissões TCP na captura.

Durante a análise, foi identificado tráfego Telnet. Como o protocolo não oferece criptografia, o conteúdo de uma sessão pode ser inspecionado diretamente nos pacotes capturados.

## Análise registrada

As anotações originais descrevem as seguintes etapas:

1. Identificação de consultas DNS consideradas incomuns.
2. Observação de retransmissões TCP.
3. Identificação de uma sessão Telnet.
4. Inspeção do fluxo de comunicação.
5. Interpretação dos comandos e dados visíveis na sessão.

O documento original associa a sessão a um host identificado como Windows XP.

## Conteúdo observado nas anotações

O registro original menciona:

- Comandos relacionados à navegação pelo sistema de arquivos.
- Referências a arquivos como `aierrorlog.txt` e `autoexec.uh`.
- Uma transferência ou resposta de aproximadamente 1011 bytes.
- Encerramento da sessão com o comando `exit`.

Essas informações representam a interpretação registrada durante o exercício. A captura, isoladamente, não permite afirmar que houve comprometimento real do host, exfiltração de dados ou atividade de um atacante externo.

## Conceitos relacionados

- **DNS:** resolução de nomes e análise de consultas.
- **TCP retransmission:** retransmissão de segmentos, que pode ocorrer por diferentes motivos e precisa ser interpretada no contexto da captura.
- **Telnet:** protocolo de acesso remoto sem criptografia.
- **Follow TCP Stream:** recurso do Wireshark para acompanhar o conteúdo de um fluxo TCP.

## Arquivo

A captura original foi mantida neste diretório:

[`dns-remoteshell.pcap`](./dns-remoteshell.pcap)

## Limitações

As conclusões deste exercício dependem da interpretação da captura original. A presença de Telnet, retransmissões ou consultas DNS incomuns não comprova, por si só, um incidente de segurança.

A captura deve ser tratada como material de estudo. Antes de qualquer publicação ou compartilhamento, é necessário verificar se contém endereços IP, nomes de hosts, dados de terceiros ou conteúdo sensível.

---

## English

A network traffic analysis exercise using Wireshark and a packet capture (`PCAP`), focused on protocol identification and inspection of a Telnet session.

### Context

The exercise started with the observation of DNS queries considered unusual and TCP retransmissions in the capture.

Telnet traffic was subsequently identified. Since Telnet does not provide encryption, session contents may be inspected directly in captured packets.

### Recorded analysis

The original notes describe the following steps:

1. Identifying DNS queries considered unusual.
2. Observing TCP retransmissions.
3. Identifying a Telnet session.
4. Inspecting the communication stream.
5. Interpreting commands and data visible in the session.

The original document associates the session with a host identified as Windows XP.

### Information recorded in the original notes

The notes mention filesystem navigation commands, references to files such as `aierrorlog.txt` and `autoexec.uh`, a transfer or response of approximately 1011 bytes, and session termination using the `exit` command.

These details represent the original interpretation of the exercise. The capture alone does not establish that the host was compromised, that data was exfiltrated, or that an external attacker was involved.

### Related concepts

- **DNS:** name resolution and query analysis.
- **TCP retransmission:** retransmitted segments, which may have several causes and require contextual analysis.
- **Telnet:** an unencrypted remote access protocol.
- **Follow TCP Stream:** a Wireshark feature for inspecting a TCP conversation.

### File

[`dns-remoteshell.pcap`](./dns-remoteshell.pcap)

### Limitations

The conclusions depend on the interpretation of the original capture. Telnet traffic, retransmissions, or unusual DNS queries do not independently prove a security incident.

The capture should be treated as study material. Before sharing it publicly, check for IP addresses, hostnames, third-party data, and other potentially sensitive content.