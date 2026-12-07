# Hardware — Rotom 3.0

| Subsistema | Configuração documentada |
|---|---|
| Controle | ESP32 WROOM-32 e controle PS5 |
| Acionamento | Driver ponte H e dois motores DC |
| Alimentação e interconexão | Placa perfurada com regulador, capacitores e conectores |
| Mecânica | Chassi personalizado, placa de aço na base e pesos de chumbo |
| Massa final no TRIF | 492 g |

[Esquemático de 13/11/2026](../pcb_%26_eletronics_files/Schematic_Rotom-3.0-definitivo_2026-11-13.pdf)

## Arquitetura funcional

```mermaid
flowchart TD
 A[Controle PS5] -->|Bluetooth| B[ESP32 / Bluepad32]
 B -->|GPIO e PWM| C[Ponte H]
 C --> D[Motor A]
 C --> E[Motor B]
 F[Alimentação] --> G[Regulador e distribuição]
 G --> B
 F --> C
```

Diagrama conceitual, não substitui o esquema elétrico. Modelos exatos do driver, motores, bateria e regulador da versão de competição, dimensões e valores dos capacitores precisam de confirmação; não confundir com a lista da próxima geração.

## Segurança

Fixar e encapsular os pesos de chumbo, evitar poeira e contato direto, conferir isolamento, polaridade, fixação dos cabos e proteção da bateria antes dos testes.
