# Lab 02 — Roteamento Estático

**Objetivo:** interligar duas redes locais com rotas estáticas em roteadores Cisco.

## Topologia
```
LAN A 192.168.1.0/24 — R1 — 10.0.0.0/30 — R2 — LAN B 192.168.2.0/24
```

## Configuração
Ver [`config-r1.txt`](config-r1.txt) e [`config-r2.txt`](config-r2.txt).

Pontos-chave:
- Interfaces FastEthernet com IP e `no shutdown`
- Rota estática: `ip route <rede destino> <máscara> <próximo salto>`
- Rota padrão (default) apontando para a saída quando aplicável

## Verificação
```bash
show ip route        # tabela de rotas
show ip interface brief
ping 192.168.2.1     # do host da LAN A para o gateway da LAN B
tracert 192.168.2.10 # caminho pacote a pacote
```
