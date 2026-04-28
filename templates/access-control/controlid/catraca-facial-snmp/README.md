# Control iD - Catraca Facial SNMP

Template SNMP completo para controladoras faciais Control iD, ideal para catracas de estacionamento ou controle de acesso fisico.

## Recursos Monitorados

- CPU, temperatura e carga do sistema.
- Versao de firmware, data/hora e NTP.
- Contagem e tipos de autenticacao: facial, cartao e PIN.
- Alarmes fisicos: porta, violacao, acesso forcado e buzzer.
- Estado online/offline e licenca Pro.

Inclui graficos, triggers e pre-processamento automatico.

Baseado na MIB oficial `CONTROLID-MIB`.

## Arquivo

- [`Template_ControlID_CatracaFacial_SNMP.xml`](Template_ControlID_CatracaFacial_SNMP.xml)

## Compatibilidade

- Zabbix 7.4
- Dispositivos Control iD com suporte SNMP e OIDs da `CONTROLID-MIB`

## Como Importar

1. No Zabbix, acesse `Data collection > Templates > Import`.
2. Importe o arquivo XML deste diretorio.
3. Vincule o template ao host do equipamento.
4. Configure a interface SNMP do host conforme a comunidade ou credenciais SNMP usadas no ambiente.
