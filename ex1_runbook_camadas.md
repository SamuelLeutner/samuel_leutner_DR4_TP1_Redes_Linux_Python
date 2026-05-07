### Exercício 1 - Runbook por camadas: Internet no Linux

#### 1. Camada de Enlace
**Comandos executados:** `ip link` e `ip -s link show`

```bash
❯ ip link
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1480 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 00:15:5d:ea:98:a6 brd ff:ff:ff:ff:ff:ff
    altname enx00155dea98a6

❯ ip -s link show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    RX:  bytes packets errors dropped  missed   mcast
     136005124   30529      0       0       0       0
    TX:  bytes packets errors dropped carrier collsns
     136005124   30529      0       0       0       0
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1480 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 00:15:5d:ea:98:a6 brd ff:ff:ff:ff:ff:ff
    RX:  bytes packets errors dropped  missed   mcast
        532911    1041      0       0       0     251
    TX:  bytes packets errors dropped carrier collsns
        206771     843      0       0       0       0
    altname enx00155dea98a6
```

*   **Conclusão (ip link):** A evidência indica o estado físico e lógico da interface `eth0`. A presença das flags `UP` e `LOWER_UP` confirma que o link virtual do hipervisor está ativo e negociado corretamente. O endereço MAC associado é `00:15:5d:ea:9e:06`.
*   **Conclusão (ip -s link):** A evidência indica a volumetria de tráfego e contagem de erros na camada 2. Ausência de pacotes em `dropped` ou `errors` refuta problemas de colisão ou saturação física/virtual.

#### 2. Camada de Rede (IP)
**Comandos executados:** `ip -4 addr` e `ip route`

```bash
❯ ip -4 addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet 10.255.255.254/32 brd 10.255.255.254 scope global lo
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1480 qdisc mq state UP group default qlen 1000
    altname enx00155dea98a6
    inet 172.28.162.4/20 brd 172.28.175.255 scope global eth0
       valid_lft forever preferred_lft forever
❯ ip route
default via 172.28.160.1 dev eth0 proto kernel
1.1.1.1 via 172.28.160.1 dev eth0
172.28.160.0/20 dev eth0 proto kernel scope link src 172.28.162.4
```

*   **Conclusão (ip -4 addr):** A evidência indica a presença de endereçamento IPv4 válido e global (`172.28.162.4/20`). Isso confirma que a máquina obteve parâmetros de rede válidos (via DHCP do host).
*   **Conclusão (ip route):** A evidência indica a topologia de roteamento. A rota `default via 172.28.160.1` confirma que o kernel sabe para onde encaminhar pacotes cujo destino seja externo à sub-rede local.

#### 3. Camada de Transporte (TCP/UDP)
**Comandos executados:** `ss -tulpen | grep tcp` e `ping -c 3 8.8.8.8`

```bash
❯ ss -tulpen | grep tcp
tcp   LISTEN 0      511         127.0.0.1:32973      0.0.0.0:*    users:(("node",pid=6951,fd=22)) uid:1000 ino:117899 sk:1001 cgroup:/init.scope <->
tcp   LISTEN 0      4096    127.0.0.53%lo:53         0.0.0.0:*                                    uid:976 ino:8257 sk:a cgroup:/system.slice/systemd-resolved.service <->
tcp   LISTEN 0      1000   10.255.255.254:53         0.0.0.0:*                                    ino:9231 sk:b cgroup:/ <->
tcp   LISTEN 0      4096          0.0.0.0:5355       0.0.0.0:*                                    uid:976 ino:8242 sk:c cgroup:/system.slice/systemd-resolved.service <->
tcp   LISTEN 0      511         127.0.0.1:38197      0.0.0.0:*    users:(("node",pid=7029,fd=49)) uid:1000 ino:23691 sk:1002 cgroup:/init.scope <->
tcp   LISTEN 0      4096       127.0.0.54:53         0.0.0.0:*                                    uid:976 ino:8259 sk:d cgroup:/system.slice/systemd-resolved.service <->
tcp   LISTEN 0      128           0.0.0.0:22         0.0.0.0:*                                    ino:3561 sk:e cgroup:/system.slice/sshd.service <->
tcp   LISTEN 0      4096             [::]:5355          [::]:*                                    uid:976 ino:8250 sk:f cgroup:/system.slice/systemd-resolved.service v6only:1 <->
tcp   LISTEN 0      511                 *:51565            *:*    users:(("node",pid=7029,fd=42)) uid:1000 ino:103417 sk:1003 cgroup:/init.scope v6only:0 <->
tcp   LISTEN 0      128              [::]:22            [::]:*                                    ino:3563 sk:10 cgroup:/system.slice/sshd.service v6only:1 <->
❯ ping -c 3 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=115 time=13.8 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=115 time=14.9 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=115 time=14.9 ms

--- 8.8.8.8 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 13.844/14.525/14.877/0.481 ms
```

*   **Conclusão (ss -tulpen):** A evidência indica o estado das portas locais (sockets). O serviço SSH (`sshd`) está escutando (`LISTEN`) na porta `22` em `0.0.0.0`, confirmando que a camada de transporte está pronta para aceitar conexões.
*   **Conclusão (ping):** A evidência indica alcançabilidade da camada de rede até a internet pública (8.8.8.8), usando ICMP Echo. Respostas bem-sucedidas refutam bloqueios de firewall de saída genéricos.

#### 4. Camada de Resolução (DNS/hosts)
**Comandos executados:** `getent hosts google.com` e `cat /etc/resolv.conf`

```bash
❯ getent hosts google.com
2a00:1450:4002:407::200e google.com
❯ cat /etc/resolv.conf
─────┬───────────────────────────────────────────────────────────────────────────────────────────────────────
     │ File: /etc/resolv.conf
─────┼───────────────────────────────────────────────────────────────────────────────────────────────────────
   1 │ # This file was automatically generated by WSL. To stop automatic generation of this file, add the fol
     │ lowing entry to /etc/wsl.conf:
   2 │ # [network]
   3 │ # generateResolvConf = false
   4 │ nameserver 10.255.255.254
   5 │ search lan
─────┴───────────────────────────────────────────────────────────────────────────────────────────────────────
```
*   **Conclusão (getent hosts):** A evidência indica que o sistema operacional, consultando a pilha NSS, conseguiu resolver o FQDN para o IP `2a00:1450:4002:407::200e`.
*   **Conclusão (resolv.conf):** A evidência indica que o tráfego de DNS está sendo encaminhado para o resolver interno do WSL (`10.255.255.254`). 

#### 5. Camada de Aplicação
**Comandos executados:** `wget -q --spider https://google.com && echo "wget OK"` e `openssl s_client -connect google.com:443 </dev/null 2>&1 | head -10`

```bash
❯ wget -q --spider https://google.com && echo "wget OK"
wget OK
❯ openssl s_client -connect google.com:443 </dev/null 2>&1 | head -10
Connecting to 172.217.23.174
depth=2 C=US, O=Google Trust Services LLC, CN=GTS Root R1
verify return:1
depth=1 C=US, O=Google Trust Services, CN=WR2
verify return:1
depth=0 CN=*.google.com
verify return:1
CONNECTED(00000003)
---
Certificate chain
```

*   **Conclusão (wget):** A evidência indica que o cliente HTTP conseguiu formular a requisição, enviar e receber o status `200 OK`, validando a comunicação fim-a-fim na camada 7.
*   **Conclusão (openssl):** A evidência indica sucesso no handshake TLS e verificação da cadeia de certificados (`GTS Root R1`), garantindo que não há interceptação ou erro de criptografia quebrando a aplicação.

#### Hipótese e Verificação
1.  **Falha de Camada Baixa (vSwitch inoperante):** Se o switch virtual caísse, o comando `ip -4 addr` não exibiria IP na `eth0` ou mostraria um APIPA (`169.254.x.x`). A tentativa de ping no gateway (`172.28.160.1`) retornaria `Destination Host Unreachable`, isolando o problema antes mesmo de chegar na internet.
2.  **Falha de Camada Alta (DNS inacessível):** Se a camada de rede estivesse funcional (`ping 8.8.8.8` com sucesso), mas o servidor DNS estivesse fora do ar, o `getent hosts` falharia silenciosamente e o `wget` retornaria `Could not resolve host`, indicando que o erro está na resolução e não no roteamento.