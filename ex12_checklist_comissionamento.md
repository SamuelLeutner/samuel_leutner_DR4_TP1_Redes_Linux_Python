### Exercício 12 - Checklist de comissionamento de conectividade

#### 1. Checklist Operacional

| Item   | Objetivo (O que validar)   | Comando(s)                                                  | Evidência Esperada                              | Status     |
| :----- | :------------------------- | :---------------------------------------------------------- | :---------------------------------------------- | :--------- |
| **1**  | Validar IPv4 Operacional   | `ip -4 addr show eth0`                                      | Endereço IP global presente na máscara correta. | [X] Passou |
| **2**  | Validar IPv6 Operacional   | `ip -6 addr show eth0`                                      | Endereço unicast Global (ex: `2000::/3`).       | [ ] Falhou |
| **3**  | Validar Rota Default V4    | `ip -4 route \| grep default`                               | `default via 172.28.160.1 dev eth0`.            | [X] Passou |
| **4**  | Validar Rota Default V6    | `ip -6 route \| grep default`                               | Linha `default via fe80::... dev eth0`.         | [ ] Falhou |
| **5**  | Validar Resolução DNS Ext. | `getent hosts google.com`                                   | IP retornado validando a cadeia de resolução.   | [X] Passou |
| **6**  | Validar Integridade DNS    | `cat /etc/resolv.conf`                                      | Apontamento para nameserver correto do host.    | [X] Passou |
| **7**  | Validar Hostname           | `hostnamectl status`                                        | Nome configurado conforme o padrão de infra.    | [X] Passou |
| **8**  | Validar Exposição TCP      | `ss -tulpen`                                                | Serviços críticos não devem usar bind 0.0.0.0.  | [X] Passou |
| **9**  | Validar Postura de Forward | `cat /proc/sys/net/ipv4/ip_forward`                         | Deve estar como `0` em servidores de aplicação. | [X] Passou |
| **10** | Validar Saída de Aplicação | `wget -q --spider https://google.com` | Retorno limpo e sem timeout.                    | [X] Passou |


#### 2. Evidências da Execução do Checklist

```bash
❯ ip -4 addr show eth0
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1480 qdisc mq state UP group default qlen 1000
    altname enx00155d86219f
    inet 172.28.162.4/20 brd 172.28.175.255 scope global eth0
       valid_lft forever preferred_lft forever
❯ ip -4 route | grep default
default via 172.28.160.1 dev eth0 proto kernel
❯ getent hosts google.com
2a00:1450:4002:407::200e google.com
❯ cat /proc/sys/net/ipv4/ip_forward
─────┬───────────────────────────────────────────────────────────────────────────────────────────────────────────────
     │ File: /proc/sys/net/ipv4/ip_forward
─────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────
   1 │ 0
─────┴───────────────────────────────────────────────────────────────────────────────────────────────────────────────

```

#### 3. Decisões Técnicas
*   **Justificativa sobre Rotas:** Em caso de falha sistêmica do link principal, a contingência envolveria a remoção imediata da rota defeituosa (`ip route del default`) e a adição de uma rota manual (`ip route add default via <IP_SECUNDARIO>`) apontando para um túnel VPN ou link de backup, mitigando o tempo de indisponibilidade enquanto o fornecedor de link reestabelece a rota principal.
*   **Justificativa sobre Resolução:** O uso do arquivo local `/etc/hosts` é estritamente contingencial. Ele só deve ser utilizado para *overrides* temporários durante troubleshooting ou para vincular *hard-code* dependências hiper-críticas necessárias antes da inicialização do serviço DNS. Jamais deve ser usado como substituto de DNS em produção, sob risco de quebra silenciosa durante escalonamento automático de microsserviços.
