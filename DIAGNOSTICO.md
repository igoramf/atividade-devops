# Diagnóstico

## Agente e modelo
Claude Code, com o modelo Claude Opus 5.6.

## Trecho do log entregue ao agente
Job `test` do [primeiro run](https://github.com/igoramf/atividade-devops/actions/runs/51175933790), lido pelo próprio agente com `gh run view --log-failed`:

```
    def test_pedido_feito_a_noite_conta_no_dia_da_loja():
        # Pedido feito às 22h30 do dia 1º de março no horário da loja.
        pedidos = [{"criado_em": instante(2026, 3, 2, 1, 30), "valor_centavos": 4990}]
>       assert vendas_por_dia(pedidos) == {"2026-03-01": 4990}
E       AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}

tests/test_relatorio.py:22: AssertionError
========================= 1 failed, 6 passed in 0.02s ==========================
```

## Causa apontada pelo agente
`data_do_pedido` chamava `datetime.fromtimestamp` sem informar o fuso, então a data dependia do relógio da máquina. O pedido das 22h30 de 1º de março em Campina Grande é 01h30 de 2 de março em UTC, que é o fuso do runner. Na máquina local, em UTC-3, o teste passava por coincidência.

## A causa estava certa?
Sim. Antes da correção, o mesmo teste falhou localmente com `TZ=UTC`, com o mesmo erro do log, e com `TZ=Asia/Tokyo` três testes falharam. Depois da correção, a suíte passou em America/Fortaleza, UTC, Asia/Tokyo, Pacific/Kiritimati e Pacific/Pago_Pago, e o relatório saiu igual em todos.

## Correção aplicada
Em `loja/relatorio.py`, a conversão passou a usar explicitamente `ZoneInfo("America/Fortaleza")`, o fuso de Campina Grande. O pacote `tzdata` entrou no `requirements.txt` para funcionar também em máquinas sem a base de fusos do sistema, como o Windows. Nada mudou em `tests/`.

Definir `TZ` no workflow também deixaria o run verde, mas foi descartado: só esconderia o erro no runner, e o relatório continuaria errado em outras máquinas.
