### Exercício 5 - Configuração IPv6

#### 1. Evidências
**Comandos executados:** ip -6 addr show e ip -6 route show

```bash
❯ ip -6 addr show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 state UNKNOWN qlen 1000
    inet6 ::1/128 scope host proto kernel_lo
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1480 state UP qlen 1000
    inet6 fe80::215:5dff:feea:98a6/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever
❯ ip -6 route show
fe80::/64 dev eth0 proto kernel metric 256 pref medium
```

#### 2. Classificação e Impacto
*   **Endereço Link-Local:** Na interface eth0, existe apenas o endereço fe80::215:5dff:feea:9e06/64. Seu escopo é estritamente link, usado automaticamente para o protocolo de descoberta de vizinhos (NDP), não sendo roteável. Não há presença de IP Global Unicast.
*   **Impacto da Rota Default:** Não existe rota default IPv6. O impacto prático é que, mesmo se o host tentasse se comunicar em IPv6, ele sofreria uma falha imediata de roteamento para a internet (Network Unreachable), ocorrendo fallback de aplicação (Happy Eyeballs) para o protocolo IPv4.
*   **Comparação de Interfaces:** A interface local (lo) possui o endereço de loopback ::1/128, que é vital para comunicação inter-processos nativa no próprio sistema em dual-stack. A interface eth0 deveria possuir um endereço global (2000::/3) fornecido por um roteador de borda, o que está ausente no atual isolamento do WSL.
