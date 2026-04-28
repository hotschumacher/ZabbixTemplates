# Zabbix Template Cisco Catalyst 1200 SNMP

Template Zabbix para monitorar switches **Cisco Catalyst 1200 Series** via SNMP, com foco em observabilidade prática: inventário, saúde ambiental, temperatura, ventilador, fontes, serviços de gestão e interfaces de rede.

Este template foi criado para Zabbix **7.4** e validado em switches **Cisco Catalyst C1200-48T-4G** com firmware **4.1.9.85** e `sysObjectID`:

```text
1.3.6.1.4.1.9.1.3219
```

## O Que Coleta

- Inventário do switch: descrição, modelo, serial, MAC base, firmware ativo e imagem ativa.
- Temperatura da unidade, limite de alerta e limite crítico reportados pelo próprio equipamento.
- Status térmico geral.
- Status de ventilador e rotação em RPM.
- Status de fontes de alimentação.
- LED de sistema.
- Uptime e alerta de reboot recente.
- Serviços de gestão: HTTPS, SSH, HTTP e Telnet.
- Discovery de interfaces `GigabitEthernet` e `Port-Channel`.
- Tráfego de entrada/saída por interface.
- Erros e descartes por interface.
- Gráficos de tráfego, qualidade de interface e temperatura.

## Arquivos

- [`templates/template_cisco_catalyst_1200_snmp_zabbix_7.4.yaml`](templates/template_cisco_catalyst_1200_snmp_zabbix_7.4.yaml): template pronto para importar.
- [`docs/oids.md`](docs/oids.md): referência dos OIDs usados.

## Como Importar

1. No Zabbix, acesse `Data collection > Templates > Import`.
2. Importe o arquivo YAML em `templates/`.
3. Configure o macro `{$SNMP_COMMUNITY}` no host ou no grupo de hosts.
4. Vincule o template ao host do switch.
5. Aguarde as regras de discovery criarem os itens de interface, fan, fonte e sensores.

## Macros Principais

| Macro | Padrão | Uso |
| --- | --- | --- |
| `{$SNMP_COMMUNITY}` | `CHANGE_ME_READ_ONLY` | Comunidade SNMP somente leitura. Sobrescreva no host/grupo. |
| `{$CISCO.C1200.TEMP.WARN}` | `55` | Limite preventivo de temperatura em Celsius. |
| `{$CISCO.C1200.TEMP.HIGH}` | `65` | Limite alto de temperatura em Celsius. |
| `{$CISCO.C1200.REBOOT.MIN.UPTIME}` | `10m` | Uptime mínimo antes de alertar reboot recente. |
| `{$CISCO.C1200.IF.ERRORS.WARN}` | `5` | Erros por segundo antes de alerta preventivo. |
| `{$CISCO.C1200.HTTP.ALLOWED}` | `0` | Defina `1` se HTTP aberto for aceitável no seu ambiente. |

## Compatibilidade

Validado em:

- Zabbix 7.4
- Cisco Catalyst C1200-48T-4G
- Firmware 4.1.9.85
- SNMP v2c

Pode funcionar em outros modelos Catalyst 1200/1300 que exponham as mesmas MIBs Cisco Small Business, mas valide os OIDs ambientais antes de usar em produção.

## Observações de Segurança

- Use comunidade SNMP somente leitura.
- Restrinja SNMP por ACL ao servidor Zabbix.
- Não publique comunidades, IPs internos, nomes de hosts, seriais ou localização física.
- Sempre que possível, avalie SNMPv3 com autenticação e criptografia.

## Palavras-Chave

Zabbix, Zabbix 7.4, Cisco Catalyst 1200, Cisco C1200, C1200-48T-4G, SNMP, template SNMP, Cisco Small Business MIB, temperatura, fan, PSU, interface discovery, IF-MIB, ENTITY-MIB, monitoramento de switch.
