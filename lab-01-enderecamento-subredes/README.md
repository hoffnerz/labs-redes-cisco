# Lab 01 — Endereçamento IP e Sub-redes

**Objetivo:** planejar e configurar o endereçamento de uma rede local segmentada.

## Cenário
Uma empresa precisa dividir a rede `192.168.10.0/24` em 4 sub-redes iguais (administrativo, vendas, TI e visitantes).

## Plano de endereçamento
| Sub-rede | Rede | Gateway | Hosts utilizáveis | Broadcast |
|---|---|---|---|---|
| Administrativo | 192.168.10.0/26 | .1 | .2 – .62 | .63 |
| Vendas | 192.168.10.64/26 | .65 | .66 – .126 | .127 |
| TI | 192.168.10.128/26 | .129 | .130 – .190 | .191 |
| Visitantes | 192.168.10.192/26 | .193 | .194 – .254 | .255 |

## Conceitos
- Máscara /26 = 255.255.255.192, 64 endereços por sub-rede, 62 hosts utilizáveis
- Gateway = primeiro endereço utilizável de cada sub-rede
- Segmentação isola tráfego e melhora a segurança

## Verificação
```bash
ping 192.168.10.1    # gateway da própria sub-rede
ipconfig             # conferir IP/máscara/gateway no host
```
