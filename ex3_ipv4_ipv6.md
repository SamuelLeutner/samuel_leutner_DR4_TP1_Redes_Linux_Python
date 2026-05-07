### Exercício 3 - IPv4 vs IPv6: inventário e prontidão operacional

#### 1. Evidências de Execução
**Comandos executados:** ip -4 addr, ip -6 addr, ip -4 route, ip -6 route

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
❯ ip -6 addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 state UNKNOWN qlen 1000
    inet6 ::1/128 scope host proto kernel_lo
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1480 state UP qlen 1000
    inet6 fe80::215:5dff:feea:98a6/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever
❯ ip -4 route
default via 172.28.160.1 dev eth0 proto kernel
1.1.1.1 via 172.28.160.1 dev eth0
172.28.160.0/20 dev eth0 proto kernel scope link src 172.28.162.4
❯ ip -6 route
fe80::/64 dev eth0 proto kernel metric 256 pref medium

```

#### 2. Respostas Técnicas baseadas nas Evidências

*   **Qual é o IPv4 principal e seu prefixo?**
    O endereço IPv4 principal é `172.28.162.4` e seu prefixo de sub-rede é `/20` (o que equivale à máscara 255.255.240.0).
*   **Existe IPv6 fe80::/10? Em qual interface?**
    Sim. Existe o endereço Link-Local `fe80::215:5dff:feea:9e06/64` e ele está vinculado à interface principal `eth0`.
*   **Existe rota default IPv4? E IPv6?**
    Para o IPv4, **sim**, existe a rota `default via 172.28.160.1`.
    Para o IPv6, **não** existe rota default (a tabela mostra apenas a rota para a própria sub-rede local `fe80::/64`).

#### 3. Conclusão de Prontidão Operacional

**Meu host NÃO está operacionalmente pronto para IPv6.**

Esta conclusão é sustentada por duas evidências objetivas extraídas do inventário:
1.  **Ausência de Endereço Global Unicast (GUA):** O comando `ip -6 addr` retornou apenas um IP de escopo `link` (iniciado em fe80::). Este escopo é não-roteável na internet pública, servindo exclusivamente para o protocolo NDP (Neighbor Discovery) no mesmo segmento L2.
2.  **Ausência de Gateway Padrão IPv6:** O comando `ip -6 route` não possui a entrada `default via`. Sem uma rota de último recurso apontando para o roteador de borda IPv6, o kernel do sistema operacional descartará com "Network Unreachable" qualquer pacote cujo destino seja um IP externo (como um servidor web IPv6-only).
