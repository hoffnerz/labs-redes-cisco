# Lab 03 — Roteamento Dinâmico com RIPv2

**Objetivo:** interligar três cidades com roteamento dinâmico, sem rotas manuais.

![Topologia](topologia.png)

## Topologia
| Cidade | LAN | Enlace |
|---|---|---|
| Cuiabá | 192.168.10.0/24 | Cuiabá–Goiânia: 10.0.1.0/30 |
| Goiânia | 192.168.20.0/24 | Goiânia–Brasília: 10.0.2.0/30 |
| Brasília | 192.168.30.0/24 | — |

## Por que RIPv2?
- Anuncia as redes automaticamente entre roteadores vizinhos
- Suporta máscaras variáveis (VLSM), diferente do RIPv1
- Se um enlace cai, as rotas se ajustam sozinhas

## Configuração (exemplo — Goiânia)
```
router rip
 version 2
 network 192.168.20.0
 network 10.0.1.0
 network 10.0.2.0
 no auto-summary
```
Configs completas: [`config-cuiaba.txt`](config-cuiaba.txt) · [`config-goiania.txt`](config-goiania.txt) · [`config-brasilia.txt`](config-brasilia.txt)

## Verificação
```bash
show ip route          # rotas aprendidas aparecem com "R"
show ip protocols      # redes anunciadas e vizinhos
ping 192.168.30.1      # de Cuiabá até Brasília, passando por Goiânia
```
