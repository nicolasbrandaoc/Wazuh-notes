

o FIREWALL do windows precisa estar ativo em todas as redes

editar no ossec.conf do agente



```
<command>
    <name>netsh</name>
    <executable>netsh.exe</executable>
    <timeout_allowed>yes</timeout_allowed>
</command>

<active-response>
    <disabled>no</disabled>
    <command>netsh</command>
    <location>local</location>
    <rules_id>100900</rules_id>
</active-response>


```



editar no /var/ossec/etc/rules/local_rules.xml

```

<group name="rdp">
    <rule id="100900" level="15" frequency="5" timeframe="60">
        <if_matched_sid>60122</if_matched_sid>
        <description>IP BLOQUEADO NO FIREWALL DO WINDOWS - Possivel ataque RDP: 3 failed logins in a short period of time</description>
    </rule>
</group>

```


colocar no ossec do server

/var/ossec/etc/ossec.conf


```
<active-response>
    <disabled>no</disabled>
    <command>netsh</command>
    <location>local</location>
    <rules_id>100900</rules_id>
</active-response>
```




testar<command>


hydra -l vitor -P /usr/share/wordlists/rockyou.txt -s porta ip rdp -V

