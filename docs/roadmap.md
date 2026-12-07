# Roadmap — próxima geração

Arquitetura em estudo, sem denominação oficial de versão e sem validação elétrica ou mecânica concluída.

| Componente | Proposta | Situação |
|---|---|---|
| Transmissor | CT10B | Planejado |
| Receptor | F-10A (F-06A também avaliado) | Em avaliação |
| Bateria | LiPo 3S, 650 mAh | Planejada |
| Regulador | Mini360 | Planejado |
| Motores | JGA16-030 DC escovados | Planejados |
| ESC | Duplo, compacto, bidirecional, para DC escovado | A definir |

```mermaid
flowchart TD
 A[CT10B] -->|RF| B[Receptor em avaliação]
 B -->|Sinal RC compatível| C[ESC duplo]
 D[LiPo 3S] --> C
 D --> E[Mini360]
 E --> B
 C --> F[Motor A]
 C --> G[Motor B]
```

Diagrama conceitual; não é instrução de ligação. A bateria 3S tem 11,1 V nominais e 12,6 V carregada.

## Validações pendentes

- Confirmar tensão nominal e corrente de bloqueio dos motores.
- Selecionar ESC com margem de corrente, compatibilidade 3S, reversão e mistura diferencial (no rádio ou ESC).
- Confirmar protocolo e tensão do receptor e capacidade do regulador; evitar conflito entre BEC e alimentação externa.
- Validar fail-safe, proteção da bateria, temperatura, autonomia e interferência.
- Otimizar espaço e distribuição de massa; conferir regulamento da próxima competição.

Não tratar os componentes propostos como instalados no Rotom 3.0.
