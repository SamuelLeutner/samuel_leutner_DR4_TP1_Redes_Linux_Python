### Exercício 8 - Hostnames

#### 1. Evidências do Estado Atual e Modificação
**Comandos executados:** hostnamectl e hostname

```bash
❯ sudo hostnamectl set-hostname dr4-samuel-node
❯ hostnamectl
Failed to query product UUID, ignoring: Access denied
Failed to query hardware serial, ignoring: Access denied
 Static hostname: dr4-samuel-node
       Icon name: computer-container
         Chassis: container 📦
      Machine ID: 3e52770c592f4428944bc8f407de82ac
         Boot ID: 7a6377f1297744119f80b93c9b1b2b2e
  Virtualization: wsl
Operating System: Arch Linux
          Kernel: Linux 6.6.87.2-microsoft-standard-WSL2
    Architecture: x86-64
```

#### 2. Convenção e Ajuste
*   **Convenção Definida:** A padronização escolhida foi dr4-samuel-node.
*   **Justificativa:** O formato <disciplina>-<usuário>-<papel> atende a requisitos profissionais de rastreabilidade. Ele identifica de imediato o escopo do ambiente (dr4), a propriedade (Samuel) e a sua função na topologia (node). Isso é essencial para indexação de logs no Elasticsearch ou Prometheus, além de facilitar automações via Ansible baseadas em expressões regulares do hostname.
*   **Ajuste de /etc/hosts:** Em ambientes de produção, após modificar o hostname, é fundamental editar a linha correspondente em /etc/hosts (de 127.0.1.1 AlienwareM16R2 para 127.0.1.1 dr4-samuel-node). Isso evita problemas de resolução local, garantindo que o próprio servidor e comandos administrativos (como sudo) não sofram timeouts tentando descobrir o IP do seu próprio host.
