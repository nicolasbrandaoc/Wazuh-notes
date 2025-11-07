
## 🧩 Passo a passo para silenciar a regra 60179 (sem desativar o alerta)

1. **Edite o arquivo de regras locais** no manager:
    

`sudo nano /var/ossec/etc/rules/local_rules.xml`

2. **Adicione o bloco abaixo** dentro do `<group name="local,">`  
    (se não existir o grupo, pode criar o arquivo inteiro assim):
    
```
<group name="local,">   

<!-- Desabilita envio de e-mail para a rule 60179 -->   
	<rule id="60179" level="10" overwrite="yes">     
	<if_sid>60179</if_sid>     
	<description>Remote Desktop Users Group Changed (sem e-mail)</description>         <options>no_email_alert</options>   
</rule> 

</group>

```


> 🔹 Isso **mantém o alerta ativo** no Wazuh (aparece no dashboard, logs, etc.),  
> mas **nenhum e-mail é enviado** quando a regra 60179 dispara.