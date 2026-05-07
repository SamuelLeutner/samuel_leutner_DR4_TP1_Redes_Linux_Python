### Exercício 4 - Routing table com ip route

#### 1. Evidência Inicial
**Comando executado:** ip route

```bash
❯ ip route
default via 172.28.160.1 dev eth0 proto kernel
1.1.1.1 via 172.28.160.1 dev eth0
172.28.160.0/20 dev eth0 proto kernel scope link src 172.28.162.4
```

#### 2. Identificação de Rotas
*   **Rota Default:** O tráfego sem destino específico vai para o gateway 172.28.160.1 através da interface eth0. A ausência de métrica explícita indica a métrica padrão (0) para rotas originadas pelo kernel.
*   **Rotas Conectadas:** A rede local 172.28.160.0/20 está diretamente conectada à interface eth0, permitindo comunicação de camada 2 (ARP) com qualquer IP neste escopo.


#### 3. Simulação de Decisões do Kernel
1.  **Destino Local (ex: 172.28.162.100):** A rota conectada (172.28.160.0/20) "vence". **Justificativa:** Pela regra de *longest prefix match* (maior correspondência de prefixo), um bloco /20 é mais específico do que a rota default /0. O pacote é entregue diretamente via MAC Address local.
2.  **Destino Público (ex: 8.8.8.8):** A rota default "vence". **Justificativa:** Como não há uma rota explícita para a rede 8.8.8.8, o pacote cai na rota de último recurso (0.0.0.0/0) e é encaminhado para o MAC do gateway.
3.  **Destino "Fora da LAN" (ex: 10.0.0.5):** A rota default "vence". **Justificativa:** Redes privadas isoladas para as quais não há rota estática explícita também caem no roteamento default. Caberá ao gateway 172.28.160.1 saber como (ou se deve) alcançar a rede 10.x.x.x.


#### 4. Riscos Operacionais
Três consequências técnicas de uma rota default incorreta:
1.  **Blackhole (Buraco Negro):** O tráfego externo é enviado para um gateway inexistente ou offline, paralisando serviços dependentes de internet sem derrubar o status físico (UP) da interface.
2.  **Roteamento Assimétrico:** Respostas a conexões podem tentar voltar por caminhos não mapeados, quebrando o state-tracking de firewalls corporativos e derrubando sessões TCP ativas.
3.  **Vazamento de Tráfego:** Tráfego que deveria trafegar obrigatoriamente por uma interface VPN segura acaba sendo escoado para a internet pública (gateway limpo) se a métrica da rota default for superior à da rota segura.
