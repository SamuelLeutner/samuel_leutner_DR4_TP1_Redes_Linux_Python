### Exercício 7 - Rotas manuais

#### 1. Evidência da Alteração de Rota
**Comandos executados:** sudo ip route add 1.1.1.1/32 via 172.28.160.1 dev eth0 e ip route

```bash
❯ sudo ip route add 1.1.1.1/32 via 172.28.160.1 dev eth0
[sudo] password for samuelleutner:
❯ ip route
default via 172.28.160.1 dev eth0 proto kernel
1.1.1.1 via 172.28.160.1 dev eth0
172.28.160.0/20 dev eth0 proto kernel scope link src 172.28.162.4
```

*   **O que mudou:** Uma nova rota estática explícita foi inserida no kernel. Ela obriga que qualquer tráfego estritamente destinado ao IP 1.1.1.1 seja encaminhado para o gateway 172.28.160.1 pela interface eth0, ganhando precedência sobre a rota default.

#### 2. Justificativa Técnica (Uso do prefixo /32)
A escolha técnica da máscara /32 (host route) foi feita porque ela afeta única e exclusivamente o IP alvo (1.1.1.1), garantindo precisão na manipulação de tráfego. O risco de utilizar um prefixo maior, como /8, seria o sequestro inadvertido de mais de 16 milhões de endereços IP da rede. Uma rota genérica inserida incorretamente desviaria pacotes de múltiplos outros serviços legítimos, podendo causar um blecaute massivo de comunicações do servidor.


#### 3. Plano de Rollback
Caso a alteração de rota interrompa a conectividade (como a queda da sessão SSH do administrador), o plano de rollback imediato consiste em:
1.  **Acesso Out-Of-Band (OOB):** Acessar a máquina fisicamente, via console do hipervisor (no caso, via prompt do host Windows) ou iLO/iDRAC, contornando a dependência da placa de rede afetada.
2.  **Identificação e Deleção:** Rodar ip route para identificar o prefixo problemático recém-inserido, seguido de ip route del <prefixo_errado> para limpar a entrada estática da tabela em memória.
3.  **Reinício de Gerência de Rede:** Em caso de perda total de rastreabilidade na tabela, executar systemctl restart systemd-networkd (ou NetworkManager), forçando o kernel a descartar as rotas estáticas manuais e reconstruir a tabela com base nos parâmetros entregues pelo DHCP do gateway virtual.
