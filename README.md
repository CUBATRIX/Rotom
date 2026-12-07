# Rotom — Robô Sumô Radiocontrolado

**Cubatrix | Robótica competitiva | Engenharia e sistemas embarcados**

![Versão](https://img.shields.io/badge/Rotom-3.0-blue)
![TRIF](https://img.shields.io/badge/TRIF%202026-2%C2%BA%20lugar-silver)
![Massa](https://img.shields.io/badge/massa-492%20g-blue)
![ESP32](https://img.shields.io/badge/ESP32-WROOM--32-blue)
![Arduino](https://img.shields.io/badge/IDE-Arduino-00979D)

O Rotom é um robô sumô radiocontrolado desenvolvido pela equipe Cubatrix para competições de robótica, integrando eletrônica, programação embarcada e projeto mecânico.

## Conquista — TRIF 2026

Em 28 de novembro de 2026, o Rotom 3.0 conquistou o **segundo lugar na categoria sumô radiocontrolado** do TRIF. A massa final do robô foi de **492 g**, após a adição de novos pesos de chumbo.

Desde a apresentação na PGTech, a equipe desenvolveu um novo chassi, uma placa perfurada com regulador de tensão, capacitores e conectores, uma base de aço e ajustes de distribuição de massa.

## Galeria — Rotom 3.0

| | | |
|---|---|---|
| ![Rotom 3.0 — foto 1](image/WhatsApp%20Image%202026-11-13%20at%2014.02.32.jpeg) | ![Rotom 3.0 — foto 2](image/WhatsApp%20Image%202026-11-13%20at%2014.02.33%20%281%29.jpeg) | ![Rotom 3.0 — foto 3](image/WhatsApp%20Image%202026-11-13%20at%2014.02.33.jpeg) |

## Especificações

| Característica | Rotom 3.0 |
|---|---|
| Categoria | Sumô radiocontrolado |
| Massa final | 492 g |
| Controle | PS5 via Bluetooth |
| Microcontrolador | ESP32 WROOM-32 |
| Firmware | Arduino / Bluepad32 |
| Acionamento | Ponte H, dois motores DC |
| Estrutura | Chassi personalizado, base de aço e pesos de chumbo |
| Eletrônica | Placa perfurada personalizada |

## Arquitetura de controle

```mermaid
flowchart LR
 A[Controle PS5] -->|Bluetooth| B[ESP32 / Bluepad32]
 B -->|PWM e GPIO| C[Ponte H]
 C --> D[Motor A]
 C --> E[Motor B]
```

R2 controla a aceleração para frente, L2 a marcha à ré e o analógico esquerdo a direção. O firmware aplica mistura diferencial e parada dos motores na desconexão.

## Documentação

| Documento | Conteúdo |
|---|---|
| [Rotom 3.0](docs/rotom-3.0.md) | Configuração de competição |
| [Hardware](docs/hardware.md) | Eletrônica e mecânica |
| [Firmware](docs/firmware.md) | Pinagem, controle e limitações |
| [Histórico](docs/historico.md) | Evolução do projeto |
| [Competições](docs/competicoes.md) | PGTech e TRIF |
| [Roadmap](docs/roadmap.md) | Próxima geração em estudo |
| [CHANGELOG](CHANGELOG.md) | Registro de alterações |

### Arquivos técnicos

- [Firmware 1.3](src/robosumo1.3/robosumo1.3.ino)
- [Esquemático definitivo do Rotom 3.0](pcb_%26_eletronics_files/Schematic_Rotom-3.0-definitivo_2026-11-13.pdf)
- [Documentação histórica de agosto](files/Projeto_rob%C3%B4_sumo_24_08_26.pdf)
- [Arquivos históricos de eletrônica](pcb_%26_eletronics_files/)
- [Códigos-fonte](src/)

## Próximos passos

A equipe estuda uma arquitetura mais compacta com rádio CT10B, receptor RC, bateria LiPo 3S de 650 mAh, regulador Mini360, motores JGA16-030 e ESC duplo para motores DC escovados. A seleção do ESC e a validação de compatibilidade elétrica permanecem pendentes. Esses componentes não representam a configuração consolidada do Rotom 3.0.

## Equipe

- Eletrônica: Davi Matsumori
- Programação: Alisson Lopes
- Design mecânico: Rafael Xavier

## Agradecimentos

Agradecemos especialmente ao coordenador Marcelo Coelho e a Felipe Sadami por todo o apoio e ensinamentos que contribuíram para a evolução do Rotom e a conquista no TRIF.

O projeto continua em desenvolvimento, com a configuração de competição preservada como referência.
