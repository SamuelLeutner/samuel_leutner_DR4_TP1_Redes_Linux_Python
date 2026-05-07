### Exercício 11 - Linux como roteador

#### 1. Evidências da Alteração (IP Forwarding)
**Comandos executados:** sudo sysctl -w net.ipv4.ip_forward=1 e cat /proc/sys/net/ipv4/ip_forward

```bash
❯ sudo sysctl -w net.ipv4.ip_forward=1
[sudo] password for samuelleutner:
net.ipv4.ip_forward = 1
❯ cat /proc/sys/net/ipv4/ip_forward
─────┬───────────────────────────────────────────────────────────────────────────────────────────────────────────────
     │ File: /proc/sys/net/ipv4/ip_forward
─────┼───────────────────────────────────────────────────────────────────────────────────────────────────────────────
   1 │ 1
─────┴───────────────────────────────────────────────────────────────────────────────────────────────────────────────
❯
```

#### 2. Explicação Técnica
*   **O que o ip_forward=1 permite:** Ele altera o comportamento do kernel na Camada 3. Quando ativado, se um pacote chegar na interface `eth0` e o IP de destino não pertencer a este servidor Linux, em vez de descartar o pacote ("drop"), o kernel consultará sua tabela de rotas e o encaminhará ("forward") para a interface de saída correta.
*   **O que falta para virar um roteador de borda real:** Apenas habilitar o encaminhamento não resolve a comunicação com a internet. Como os IPs da rede interna são privados (RFC 1918), ainda seria obrigatório configurar o **NAT (Masquerade)** usando o `iptables` ou `nftables` para traduzir os IPs de origem antes que os pacotes saiam pela interface pública.


#### 3. Riscos de Segurança de manter o Forwarding habilitado sem política
1.  **Pivoteamento (Movimento Lateral):** Um servidor comprometido na borda DMZ pode ser abusado por atacantes para rotear pacotes maliciosos (como varreduras do Nmap) diretamente para a rede corporativa interna, contornando a segmentação lógica.
2.  **Transbordo e Esgotamento:** Rotas mal planejadas ou ataques de reflexão podem fazer pacotes transitarem indevidamente pelo servidor, gerando picos de processamento no kernel e saturação severa de banda de rede.
3.  **IP Spoofing:** Sem regras *Stateful* de firewall para inspecionar e validar pacotes, o servidor atua como uma ponte burra, permitindo que atacantes forjem pacotes IP com endereços falsos, dificultando o rastreamento da origem de um ataque.
