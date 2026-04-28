# Zabbix Templates

Colecao de templates Zabbix customizados para monitoramento SNMP, rede, seguranca e infraestrutura.

Este repositorio organiza os templates por categoria para facilitar importacao, manutencao e reutilizacao pela comunidade.

## Templates Disponiveis

| Categoria | Template | Versao Zabbix | Caminho |
| --- | --- | --- | --- |
| Rede / Cisco | Cisco Catalyst 1200 SNMP | 7.4 | [`templates/network/cisco/catalyst-1200-snmp`](templates/network/cisco/catalyst-1200-snmp) |
| Controle de acesso | Control iD Catraca Facial SNMP | 7.4 | [`templates/access-control/controlid/catraca-facial-snmp`](templates/access-control/controlid/catraca-facial-snmp) |

## Padrao Do Repositorio

Cada template deve ter sua propria pasta com:

- `README.md` com descricao, compatibilidade e instrucoes de importacao.
- Arquivo do template Zabbix em XML ou YAML.
- `docs/` quando houver referencia de OIDs, MIBs ou comportamento validado.
- `CHANGELOG.md` quando houver controle de versao do template.

## Templates Em Desenvolvimento

- Fortigate
- Switches Cisco adicionais
- Servidores Windows via Zabbix Agent 2
- Sensores ambientais SNMP
- Templates com foco em SNMPv3

## Ferramentas E Tecnologias

- Zabbix 7.4+
- SNMP
- Low Level Discovery (LLD)
- IF-MIB, ENTITY-MIB e MIBs de fabricantes
- Automacao de monitoramento e observabilidade

## Autor

Fernando Schaulin Schumacher

- GitHub: [hotschumacher](https://github.com/hotschumacher)
- LinkedIn: [linkedin.com/in/fernando-schaulin](https://www.linkedin.com/in/fernando-schaulin)

## Licenca

Este repositorio e distribuido sob a licenca MIT. Use, modifique e redistribua livremente mantendo a referencia ao autor original.
