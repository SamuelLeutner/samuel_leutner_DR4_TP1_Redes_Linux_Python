### Exercício 10 - DHCP

#### 1. Identificação e Evidências do DHCP
**Comandos executados:** ls /var/lib/dhcp/

```bash
❯ ls /var/lib/dhcp/ 2>/dev/null || echo "sem /var/lib/dhcp"
sem /var/lib/dhcp
```

#### 2. Análise da Arquitetura (Ambiente WSL)
No Arch Linux executado sob o WSL2 (Windows Subsystem for Linux), a máquina virtual não utiliza um daemon `dhclient` tradicional rodando no user-space de forma acessível, o que explica a ausência de arquivos de *lease* no diretório padrão `/var/lib/dhcp`. A gerência de IP ocorre em camada profunda pela integração com o `vSwitch do Hyper-V` do host Windows, que injeta a configuração (IP, Gateway e DNS) diretamente na inicialização da interface `eth0`.
*   **IP Concedido (via ip addr):** 172.28.162.4/20
*   **Gateway (via ip route):** 172.28.160.1
*   **DNS (via resolv.conf):** 10.255.255.254


#### 3. Ação de Contingência
Em um servidor *bare-metal* real, se o servidor DHCP cair e a máquina perder o *lease* (ficando inalcançável), a ação de contingência para manter a operação sem o serviço dinâmico exigiria o acesso via console (iLO/iDRAC) e a fixação estática dos parâmetros:
1.  **Fixar IP:** `ip addr add 172.28.162.4/20 dev eth0`
2.  **Fixar Rota:** `ip route add default via 172.28.160.1`
3.  **Fixar DNS:** Substituir temporariamente o conteúdo do `/etc/resolv.conf` por um forwarder estático (ex: `nameserver 8.8.8.8`).
