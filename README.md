# Home Lab SOC com Wazuh — Detecção e Resposta a Força-Bruta SSH

Projeto de laboratório pessoal onde montei um ambiente de SOC (Security Operations Center) do zero, usando o Wazuh como SIEM. A ideia foi simular um ataque real de força-bruta SSH contra um endpoint monitorado e acompanhar todo o ciclo: ataque, detecção, resposta e validação da resposta.

Este registro está organizado segundo as fases do ciclo de resposta a incidentes do **NIST SP 800-61**, tratando a simulação como um incidente real.

Feito para fins acadêmicos e de portfólio. Todo o ambiente roda isolado em uma rede virtual privada, sem qualquer exposição à minha rede doméstica ou à internet.

## Resumo do incidente

| Item | Detalhe |
|---|---|
| Tipo | Ataque de força-bruta contra o serviço SSH |
| Técnica MITRE ATT&CK | T1110 — Brute Force (tática: Credential Access) |
| Regra Wazuh | 5758 — Maximum authentication attempts exceeded |
| Origem | 192.168.100.30 (Kali Linux) |
| Alvo | 192.168.100.20 (`vitima`), usuário `teste` |
| Detecção | Wazuh, quase em tempo real |
| Contenção | Fail2ban: banimento automático do IP de origem |
| Validação | Hydra deixou de conseguir conectar após o banimento |

## Objetivo

Sair da teoria e colocar a mão na massa: instalar um SIEM funcional, atacar um endpoint com uma ferramenta de força-bruta real (Hydra), confirmar a detecção no Wazuh Dashboard e configurar uma contramedida automática (Fail2ban) que efetivamente interrompesse o ataque.

## Arquitetura

| Máquina | Sistema | vCPU | RAM | Disco | IP | Papel |
|---|---|---|---|---|---|---|
| wazuh-manager | Ubuntu Server 22.04 | 4 | 8 GB | 80 GB | 192.168.100.10 | SIEM: Manager + Indexer + Dashboard |
| vitima | Ubuntu Server 22.04 | 2 | 4 GB | 40 GB | 192.168.100.20 | Endpoint monitorado (Wazuh Agent) |
| kali | Kali Linux | 2 | 4 GB | 40-80 GB | 192.168.100.30 | Atacante |

As 3 VMs ficam numa NAT Network isolada (`soc-lab`, faixa `192.168.100.0/24`) no VirtualBox. Elas se enxergam entre si e têm acesso à internet, mas não têm nenhuma visibilidade da rede local do host.

![VirtualBox com a VM do Wazuh Manager](evidencias/01-vms-virtualbox-wazuh-manager.png)
![VirtualBox com a VM da vítima](evidencias/01-vms-virtualbox-vitima.png)
![VirtualBox com a VM Kali](evidencias/01-vms-virtualbox-kali.png)

---

## Fase 1 — Preparação

Antes do incidente, montei a capacidade de monitoramento e o alvo do teste.

### 1.1 Instalação do Wazuh Manager

Instalei o Wazuh 4.14 no modo all-in-one (Manager, Indexer e Dashboard juntos, na mesma VM), usando o instalador oficial. Depois fixei o IP da VM em `192.168.100.10` via Netplan, para não depender do DHCP.

![Wazuh Dashboard funcionando](evidencias/02-wazuh-instalado.png)

### 1.2 Deploy do Agent na vítima

Criei a VM `vitima`, fixei o IP dela em `192.168.100.20` e instalei o Wazuh Agent, gerado direto pelo próprio Dashboard (Agents > Deploy new agent). Em poucos segundos o agente apareceu como Active.

![Agente vitima ativo no Dashboard](evidencias/03-agente-ativo.png)

### 1.3 Preparação do alvo

Na VM vítima, criei um usuário de teste chamado `teste`, com uma senha propositalmente fraca (`teste123`) — só para fins deste laboratório mesmo — e habilitei o serviço SSH.

---

## Fase 2 — Detecção e análise

### 2.1 O ataque (simulação)

Na VM Kali, primeiro mapeei a rede com Nmap para confirmar os hosts ativos, e depois rodei o Hydra contra o SSH da vítima, usando a wordlist rockyou.txt:

```bash
nmap -sn 192.168.100.0/24
hydra -l teste -P /usr/share/wordlists/rockyou.txt ssh://192.168.100.20 -t 4 -V
```

![Hydra atacando a vítima](evidencias/04-hydra-atacando.png)

### 2.2 Detecção

O Wazuh pegou o ataque quase em tempo real, correlacionando centenas de tentativas de autenticação falhada e classificando o evento de acordo com o MITRE ATT&CK:

- Tática: Credential Access
- Técnica: Brute Force (T1110)
- Regra: 5758 - Maximum authentication attempts exceeded
- IP de origem: 192.168.100.30 (a Kali)
- Usuário-alvo: teste

![Alerta de força-bruta detalhado](evidencias/05-alerta-bruteforce.png)
![Painel de eventos de segurança](evidencias/06-eventos-seguranca.png)

### 2.3 Análise e classificação

- **Natureza:** muitas falhas de autenticação SSH em sequência, do mesmo IP, contra o mesmo usuário, o que caracteriza força-bruta (T1110).
- **Ativo afetado:** endpoint `vitima` (192.168.100.20).
- **Indicadores coletados:** IP de origem, usuário-alvo, horário e regra disparada, todos registrados pelo Wazuh.

---

## Fase 3 — Contenção

Configurei o Fail2ban na VM vítima para banir automaticamente qualquer IP que errasse o login SSH mais de 5 vezes:

```ini
[sshd]
enabled = true
port = ssh
maxretry = 5
bantime = 600
```

Resultado: o IP da Kali foi banido sozinho, sem eu precisar fazer nada manualmente.

```
Currently banned: 1
Banned IP list: 192.168.100.30
```

![Fail2ban banindo o IP do atacante](evidencias/07-resposta.png)

### Validação da contenção

Com o IP já banido, voltei para a Kali e o próprio Hydra confirmou que o ataque parou de funcionar — conexão recusada em todas as tentativas seguintes:

```
[ERROR] all children were disabled due too many connection errors
[ERROR] 1 target was disabled because of too many errors
[ERROR] 1 targets did not complete
```

![Ataque bloqueado depois do banimento do IP](evidencias/08-resposta-ataque-bloqueado.png)

---

## Fase 4 — Erradicação e recuperação

Neste laboratório não houve comprometimento: nenhuma tentativa de login foi bem-sucedida e o ataque foi interrompido pela contenção. Por isso não havia malware a remover nem sistema a restaurar. O banimento do Fail2ban é temporário (`bantime = 600`, ou seja, 10 minutos).

Numa empresa real, esta fase incluiria:

- Forçar a troca da senha do usuário-alvo e exigir MFA
- Bloquear o IP de origem no firewall perimetral, e não só no host atacado
- Confirmar que não houve acesso bem-sucedido antes de encerrar o incidente

---

## Fase 5 — Atividade pós-incidente (lições aprendidas)

Esse laboratório mostra a detecção e uma resposta automática no nível do próprio host. Numa empresa de verdade eu também:

- Abriria um ticket de incidente formal, com severidade, linha do tempo e evidências anexadas
- Investigaria se houve alguma movimentação lateral depois da tentativa de invasão
- Revisaria a política de senhas, já que a senha fraca do usuário de teste seria o ponto de entrada em um cenário real

## Stack usada

- VirtualBox (virtualização)
- Ubuntu Server 22.04 LTS (Manager e vítima)
- Kali Linux (atacante)
- Wazuh 4.14 (Manager, Indexer, Dashboard e Agent)
- Nmap (reconhecimento de rede)
- Hydra (simulação de força-bruta)
- Fail2ban (resposta automática a incidentes)

## Observações

Todos os IPs, usuários e senhas usados aqui existem só dentro da rede isolada `192.168.100.0/24` e não têm nenhuma relação com ambientes de produção. O projeto é inteiramente educacional.