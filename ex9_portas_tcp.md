### Exercício 9 - Portas TCP

#### 1. Evidência de Portas em Escuta
**Comandos executados:** ss -tulpen | grep tcp

```bash
❯ ss -tulpen | grep tcp
tcp   LISTEN 0      511         127.0.0.1:39469      0.0.0.0:*    users:(("node",pid=326,fd=22))  uid:1000 ino:7569 sk:a cgroup:/init.scope <->
tcp   LISTEN 0      4096          0.0.0.0:5355       0.0.0.0:*                                    uid:976 ino:17470 sk:b cgroup:/system.slice/systemd-resolved.service <->
tcp   LISTEN 0      4096       127.0.0.54:53         0.0.0.0:*                                    uid:976 ino:17487 sk:c cgroup:/system.slice/systemd-resolved.service <->
tcp   LISTEN 0      1000   10.255.255.254:53         0.0.0.0:*                                    ino:9226 sk:d cgroup:/ <->
tcp   LISTEN 0      4096    127.0.0.53%lo:53         0.0.0.0:*                                    uid:976 ino:17485 sk:e cgroup:/system.slice/systemd-resolved.service <->
tcp   LISTEN 0      511         127.0.0.1:34639      0.0.0.0:*    users:(("node",pid=1213,fd=52)) uid:1000 ino:23110 sk:f cgroup:/init.scope <->
tcp   LISTEN 0      128           0.0.0.0:22         0.0.0.0:*                                    ino:7503 sk:10 cgroup:/system.slice/sshd.service <->
tcp   LISTEN 0      4096             [::]:5355          [::]:*                                    uid:976 ino:17478 sk:11 cgroup:/system.slice/systemd-resolved.service v6only:1 <->
tcp   LISTEN 0      511                 *:51565            *:*    users:(("node",pid=1213,fd=45)) uid:1000 ino:23094 sk:12 cgroup:/init.scope v6only:0 <->
tcp   LISTEN 0      128              [::]:22            [::]:*                                    ino:7505 sk:13 cgroup:/system.slice/sshd.service v6only:1 <->
```

#### 2. Escolha e Justificativa de Portas
*   **Porta Comum Identificada:** A porta 22 está em uso pelo processo sshd.service, garantindo o acesso remoto do administrador via Secure Shell. Ela foi inicializada vinculada a qualquer interface pública ou local disponível (0.0.0.0).
*   **Porta Alta para Novo Serviço:** Para uma nova API ou microsserviço de backend, a porta escolhida seria a 50051. **Justificativa:** Ela pertence ao range de portas efêmeras altas. Portas acima de 1024 não são privilegiadas no kernel do Linux, o que significa que o serviço pode (e deve) ser executado por um usuário comum (sem privilégios root), respeitando o princípio do menor privilégio, garantindo mais segurança em caso de invasão da aplicação.


#### 3. Risco: Bind em 0.0.0.0 vs 127.0.0.1
Fazer o "bind" (vincular o socket) em 0.0.0.0 (Any) instrui a aplicação a escutar conexões oriundas de todas as interfaces de rede do servidor, expondo o serviço diretamente à internet pública caso não exista um firewall de borda. Já o bind em 127.0.0.1 (Localhost) restringe a conexão exclusivamente a processos que rodem na própria máquina. Para serviços sensíveis de backend (como um banco de dados MySQL ou Postgres) ou um proxy reverso interno, o uso de 127.0.0.1 é mandatório para isolar a superfície de ataque de acessos externos.
