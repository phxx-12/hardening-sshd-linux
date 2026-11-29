# Hardening de Servidor Linux SSHD (`ubuntu-sec-lab`) 🐧🔐

Implementação de arquitetura de **Defesa em Profundidade** em servidor Ubuntu Server, cobrindo desde a auditoria de linha de base (*Baseline Audit*) até isolamento de utilizadores SFTP, resposta ativa contra intrusões e alertas de auditoria em tempo real.

📄 **[Clique aqui para ler a documentação técnica completa com todas as 10 etapas e evidências (PDF)](./Hardening_Server_SSHD_Linux.pdf)**

---

## Camadas de Segurança Implementadas (v1.0)

* **Auditoria & Baseline (Etapa 1):** Cópia de segurança da configuração original e inspeção de parâmetros críticos na memória (`sshd -T`).
* **Identidade & Criptografia (Etapas 2 e 3):** Substituição total de palavras-passe por pares de chaves assimétricas **Ed25519**.
* **Arquitetura Modular & Hardening (Etapas 4 a 6):** Aplicação de políticas via `/etc/ssh/sshd_config.d/00-hardening.conf` (precedência sobre `50-cloud-init.conf`), bloqueio de `root`, lista branca (`AllowUsers`), ocultação de versão (`DebianBanner no`), aviso legal pré-autenticação (`/etc/issue.net`) e auditoria detalhada (`LogLevel VERBOSE`).
* **Rede & Defesa Ativa (Etapas 7 e 8):** Alteração da porta padrão (`22` para `2222/tcp`) via `systemd` socket override, política restritiva no **UFW** (`default deny incoming`) e banimento automatizado de força bruta via **Fail2Ban**.
* **Auditoria em Tempo Real via PAM (Etapa 9):** Gatilho nativo no subsistema PAM (`/etc/pam.d/sshd` com `pam_exec.so seteuid`) integrado ao cliente SMTP **msmtp** (TLS/STARTTLS), registando sessões localmente e disparando alertas imediatos por e-mail.
* **Confinamento com SSH Chroot Jail (Etapa 10):** Isolamento de utilizadores restritos em `/srv/jaula` com `ForceCommand internal-sftp`, bloqueio de shell interativo, túneis TCP e X11 Forwarding.

---

## Estado do Projeto: v1.0 Concluída ✅

Todas as etapas foram implementadas, testadas e validadas em ambiente de laboratório (`ubuntu-sec-lab`).

## Roadmap — Atualização Futura (v2.0) 🔮

As seguintes evoluções já estão mapeadas para a próxima atualização do projeto:

1. **Autenticação Multifator (MFA/2FA via PAM):** Integração do módulo `libpam-google-authenticator` exigindo código TOTP em conjunto com a chave Ed25519 para contas administrativas.
2. **Patches Críticos Automatizados:** Configuração do `unattended-upgrades` focado em atualizações de segurança do pacote `openssh-server`.
3. **Microssegmentação no UFW:** Restrição do tráfego da porta `2222/tcp` exclusivamente a endereços IP administrativos confiáveis ou sub-rede VPN.
