# Lab 04 — Troubleshooting de Conectividade

**Objetivo:** roteiro de diagnóstico quando um host não alcança outro.

## Checklist (do mais simples ao mais fundo)
1. **Físico/link** — cabo conectado? Porta do switch com link? Interface `up/up`?
   `show ip interface brief`
2. **Endereçamento** — IP, máscara e gateway do host batem com a sub-rede?
   `ipconfig` no host
3. **Gateway** — ping no gateway local responde?
   `ping <gateway>`
4. **Rota** — o roteador conhece a rede destino?
   `show ip route`
5. **Caminho** — onde o pacote para?
   `tracert <destino>` (Windows) / `traceroute` (Cisco)
6. **Protocolo** — vizinhos de roteamento estão trocando rotas?
   `show ip protocols`

## Erros clássicos
- Esquecer o `no shutdown` na interface
- Máscara errada (host fora da sub-rede do gateway)
- Rota estática apontando para o próximo salto errado
- `auto-summary` ligado no RIPv2 resumindo redes que não devia
