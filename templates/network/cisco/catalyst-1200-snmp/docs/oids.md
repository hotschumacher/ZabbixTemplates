# OIDs Usados

Referência dos principais OIDs usados no template Cisco Catalyst 1200 SNMP.

## Identificação

| Item | OID |
| --- | --- |
| Descrição do sistema | `1.3.6.1.2.1.1.1.0` |
| sysObjectID | `1.3.6.1.2.1.1.2.0` |
| Uptime | `1.3.6.1.2.1.1.3.0` |
| Modelo via ENTITY-MIB | `1.3.6.1.2.1.47.1.1.1.1.13.67109120` |
| Serial via ENTITY-MIB | `1.3.6.1.2.1.47.1.1.1.1.11.67109120` |

## Firmware e Hardware

| Item | OID |
| --- | --- |
| Firmware ativo | `1.3.6.1.4.1.9.6.1.101.2.4.0` |
| Firmware alternativo | `1.3.6.1.4.1.9.6.1.101.2.16.1.1.5.1` |
| Imagem ativa | `1.3.6.1.4.1.9.6.1.101.2.16.1.1.2.1` |
| PID/VID | `1.3.6.1.4.1.9.6.1.101.2.11.1.0` |
| MAC base | `1.3.6.1.4.1.9.6.1.101.2.12.0` |

## Ambiente

| Item | OID |
| --- | --- |
| Fan descrição | `1.3.6.1.4.1.9.6.1.101.83.1.1.1.2` |
| Fan status | `1.3.6.1.4.1.9.6.1.101.83.1.1.1.3` |
| Fonte descrição | `1.3.6.1.4.1.9.6.1.101.83.1.2.1.2` |
| Fonte status | `1.3.6.1.4.1.9.6.1.101.83.1.2.1.3` |
| Temperatura da unidade | `1.3.6.1.4.1.9.6.1.101.53.15.1.10.1` |
| Limite de temperatura para alerta | `1.3.6.1.4.1.9.6.1.101.53.15.1.12.1` |
| Limite de temperatura crítica | `1.3.6.1.4.1.9.6.1.101.53.15.1.13.1` |
| Status térmico geral | `1.3.6.1.4.1.9.6.1.101.53.15.1.16.1` |
| Fan RPM | `1.3.6.1.4.1.9.6.1.101.53.15.1.18.1` |
| LED de sistema | `1.3.6.1.4.1.9.6.1.101.83.8.0` |

## Interfaces

O template usa `IF-MIB` e `ifXTable` para discovery e métricas:

- `ifDescr`: `1.3.6.1.2.1.2.2.1.2`
- `ifType`: `1.3.6.1.2.1.2.2.1.3`
- `ifAdminStatus`: `1.3.6.1.2.1.2.2.1.7`
- `ifOperStatus`: `1.3.6.1.2.1.2.2.1.8`
- `ifName`: `1.3.6.1.2.1.31.1.1.1.1`
- `ifAlias`: `1.3.6.1.2.1.31.1.1.1.18`
- `ifHCInOctets`: `1.3.6.1.2.1.31.1.1.1.6`
- `ifHCOutOctets`: `1.3.6.1.2.1.31.1.1.1.10`
- `ifInErrors`: `1.3.6.1.2.1.2.2.1.14`
- `ifOutErrors`: `1.3.6.1.2.1.2.2.1.20`
- `ifInDiscards`: `1.3.6.1.2.1.2.2.1.13`
- `ifOutDiscards`: `1.3.6.1.2.1.2.2.1.19`

## Estado Ambiental

Conforme `RlEnvMonState` nas MIBs Cisco Small Business:

- `1`: normal
- `2`: warning
- `3`: critical
- `4`: shutdown
- `5`: notPresent
- `6`: notFunctioning
