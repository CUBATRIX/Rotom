# Firmware

Referência mais recente localizada: [robosumo1.3.ino](../src/robosumo1.3/robosumo1.3.ino), atualizado em 18/11/2026 (horário de Brasília).

## Dependências

ESP32, Arduino e Bluepad32. O código usa a API LEDC com ledcSetup e ledcAttachPin; verificar compatibilidade da versão do core ESP32 antes de compilar. Versões exatas das dependências ainda não registradas.

## Pinagem

| Função | Motor A | Motor B |
|---|---:|---:|
| IN1 | 19 | 17 |
| IN2 | 18 | 16 |
| PWM | 21 | 4 |

PWM: 1 kHz, 8 bits, canais 0 e 1. Comandos limitados a -255 a 255. Deadzone 80; limite de curva 180.

## Operação

R2 acelera para frente, L2 para trás (tem prioridade se ambos estiverem pressionados); analógico esquerdo X controla a direção. A mistura diferencial é aplicada quando há velocidade base diferente de zero. Monitor serial a 115200 baud; atraso de 20 ms no loop.

## Segurança e limitações

O código inicializa os motores parados e os desliga quando não há controle conectado ou ocorre desconexão. Não existe timeout explícito para dados antigos com conexão mantida. Não há giro estacionário apenas pelo analógico. A função forgetBluetoothKeys é chamada na inicialização.

Recomenda-se testar com rodas suspensas, validar perda de sinal e compatibilidade das bibliotecas. Esta análise é estática: não houve compilação nem ensaio físico. Nenhuma lógica do firmware foi alterada.
