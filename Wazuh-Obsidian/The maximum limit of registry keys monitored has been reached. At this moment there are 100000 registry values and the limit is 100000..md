

## ⚙️ Como resolver

### **1️⃣ Aumentar o limite de chaves/valores**

Edite o arquivo no agente Windows:

`C:\Program Files (x86)\ossec-agent\local_internal_options.conf`

Se não existir, crie-o.

Adicione:

`wazuh_modules.fim_registry_limit=300000 wazuh_modules.fim_registry_value_limit=300000`

Salve e reinicie o serviço:

`net stop wazuh net start wazuh`

💡 _Isso aumenta o limite para 300 mil entradas — ajuste conforme memória disponível no host (mínimo 4 GB RAM recomendado)._


