### Exercício 2 - OSI aplicado no Linux

#### 1. Evidências de Execução
**Comandos executados:** ip link, ip -4 addr, ping -c 1 8.8.8.8, ss -tuln, who, wget

```bash
❯ ip link
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1480 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 00:15:5d:ea:98:a6 brd ff:ff:ff:ff:ff:ff
    altname enx00155dea98a6

❯ ip -4 addr
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1480 qdisc mq state UP group default qlen 1000
    altname enx00155dea98a6
    inet 172.28.162.4/20 brd 172.28.175.255 scope global eth0
       valid_lft forever preferred_lft forever

❯ ping -c 1 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=115 time=14.1 ms

--- 8.8.8.8 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms

❯ ss -tuln
Netid  State   Recv-Q  Send-Q     Local Address:Port      Peer Address:Port
tcp    LISTEN  0       128              0.0.0.0:22             0.0.0.0:*
tcp    LISTEN  0       4096       127.0.0.53%lo:53             0.0.0.0:*

❯ who
samuel   tty1         2026-05-06 10:45

❯ wget -q --spider https://google.com && echo "OK"
OK
```

#### 2. Mapeamento de Comandos e Camadas (OSI -> Linux)

| Comando                | Camada OSI                              | Justificativa Técnica                                                                                                                                                                                                   |
| :--------------------- | :-------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`ip link`**          | Camada 2 (Enlace)                       | Interage diretamente com os dispositivos lógicos e físicos de rede. A saída mostra o status L2 (`UP`, `LOWER_UP`) e o endereço físico (MAC Address `00:15:5d:ea:98:a6`), operando abaixo do protocolo IP.               |
| **`arp -n`**           | Camada 2 / 3                            | *(Comando ausente/legado no Arch Linux)*. Quando utilizado, inspeciona a tabela ARP do kernel, traduzindo endereços lógicos (IP - Camada 3) em físicos (MAC - Camada 2) para comunicação de enlace na mesma rede local. |
| **`ip addr`**          | Camada 3 (Rede)                         | Mostra a configuração lógica de endereçamento do nó (ex: `172.28.162.4/20`) e seus escopos de roteamento local e global, operando puramente dentro da gerência do protocolo IP.                                         |
| **`ping`**             | Camada 3 (Rede)                         | Utiliza o protocolo ICMP encapsulado diretamente no IP para mensagens de controle e alcançabilidade fim-a-fim, não fazendo uso de portas da camada de transporte.                                                       |
| **`ss -tuln`**         | Camada 4 (Transporte)                   | Inspeciona portas lógicas e estado de multiplexação diretamente no kernel. A saída lista sockets TCP/UDP e portas em escuta (ex: porta 22), que formam a base da comunicação de transporte.                             |
| **`netstat -tuln`**    | Camada 4 (Transporte)                   | Possui a mesma função do `ss` (listar estado das portas e conexões da camada de transporte). *(Nota: Pacote `net-tools` obsoleto e substituído pelo `iproute2` no Arch).*                                               |
| **`who`**              | Camada 7 (Aplicação)                    | Interage com a sessão e registros do sistema operacional (`/var/run/utmp`) para listar processos de shell e usuários, operando estritamente no nível da aplicação e interface do usuário final.                         |
| **`openssl s_client`** | Camada 6 / 7 (Apresentação / Aplicação) | Responsável por gerenciar a cifragem, formatação TLS/SSL e validação de certificados X.509 antes de entregar a payload descriptografada para a aplicação principal.                                                     |
| **`wget`**             | Camada 7 (Aplicação)                    | Cliente HTTP/HTTPS que atua na camada mais alta, formulando e interpretando requisições em texto claro (headers e verbos HTTP), abstraindo completamente o roteamento e transporte subjacentes.                         |
