
## 🧩 1️⃣ **Análise geral**

Seu agente está com:

- `<syscheck>` a cada **900 s (15 min)**
    
- `<sca>` a cada **12 h** (ok)
    
- **Muitos diretórios em realtime**
    
- `<client_buffer>` com `queue_size=20000` e `events_per_second=1000`
    

➡️ O problema está na **quantidade de eventos em tempo real (FIM + logs)** e no limite do buffer.

---

## ⚙️ 2️⃣ **Otimizações recomendadas**

### 🔸 A) Buffer do agente

Aumente o `queue_size` e limite o EPS para equilibrar:

`<client_buffer>   <disabled>no</disabled>   <queue_size>65536</queue_size>        <!-- dobra o buffer -->   <events_per_second>500</events_per_second> <!-- reduz taxa para evitar overflow --> </client_buffer>`

> 💡 Isso dá mais espaço para acumular logs caso a conexão fique lenta por segundos/minutos.

---

### 🔸 B) Syscheck (FIM)

Atualmente:

`<frequency>900</frequency>`

➡️ Mude para **3600** (1 hora) — 15 min é muito agressivo e gera picos de eventos:

`<frequency>3600</frequency>`

E em `<synchronization>`:

`<synchronization>   <enabled>yes</enabled>   <interval>1h</interval>   <!-- em vez de 10m -->   <max_eps>3</max_eps>      <!-- reduz taxa --> </synchronization>`

> Reduz a chance de reenvio massivo.

---

### 🔸 C) Realtime nos diretórios de usuário

Essas linhas geram MUITO tráfego:

`<directories check_all="yes" realtime="yes">C:\Users\*\Desktop</directories> <directories check_all="yes" realtime="yes">C:\Users\*\Documents</directories>`

Sugestão: deixe apenas o **Startup** em realtime e os outros em varredura normal:

`<directories check_all="yes" realtime="no">C:\Users\*\Desktop</directories> <directories check_all="yes" realtime="no">C:\Users\*\Documents</directories>`

---

### 🔸 D) Logs de evento

Você está coletando **muitos canais** (Application, Security, System, PowerShell, Defender, TS Connection Manager).  
Mantenha isso, mas adicione um **limite de filtragem** opcional para PowerShell (reduz ruído):

`<localfile>   <location>Windows PowerShell</location>   <log_format>eventchannel</log_format>   <query>Event/System[EventID=4104 or EventID=4105 or EventID=4106]</query> </localfile>`

Isso coleta apenas **execuções de script**, que são os eventos realmente relevantes.

---

### 🔸 E) Syscollector

A cada 1 h é ótimo, mas se muitos hosts, pode espaçar:

`<interval>3h</interval>`

---

### 🔸 F) Wazuh Manager (lado servidor)

No manager, aumente também os buffers de recepção.  
Abra `/var/ossec/etc/local_internal_options.conf` e adicione:

`remoted.queue_size=131072 remoted.num_workers=8`

Depois:

`sudo systemctl restart wazuh-manager`

---

## 🚀 3️⃣ **Procedimento recomendado**

1. Aplique as alterações no `ossec.conf` do agente.
    
2. Reinicie o agente:
    
    `net stop wazuh net start wazuh`
    
3. No manager, monitore o log:
    
    `tail -f /var/ossec/logs/ossec.log | grep flooded`
    
    Se não aparecer mais, está resolvido.
