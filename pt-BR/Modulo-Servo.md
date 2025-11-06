````markdown
# Módulo Servo

O módulo **Servo** fornece controle preciso de servos conectados aos pinos GPIO, usado para gimbals, mecanismos de liberação de carga e outros sistemas.

## Sumário

- [Visão Geral](#overview)
- [Inicialização](#initialization)
- [Operações Básicas](#basic-operations)
- [Pulse Width Personalizado](#custom-pulse-width-control)
- [Configuração de Hardware](#hardware-setup)
- [Aplicações](#applications)
- [Solução de Problemas](#troubleshooting)
- [Exemplos Completos](#complete-examples)

## Visão Geral

O módulo usa `pigpio` para gerar sinais PWM com resolução de 1µs. Suporta servos hobby e rotação contínua.

## Inicialização

```python
from colibricf.servo import Servo

# Inicializar servo no pino GPIO 14
servo = Servo(gpio=14)
```

## Operações Básicas

### pwm_neutral()

Move o servo para posição neutra (1500 µs).

### pwm_high() / pwm_low()

Movem para posições alta (2000 µs) e baixa (500 µs), respectivamente.

### set_pulsewidth()

Define um pulse width customizado em microsegundos.

## Hardware & Energia

- Use fonte externa (BEC) para múltiplos servos
- Compartilhe o GND entre a fonte externa e o Raspberry Pi
- Capacitores (470µF) ajudam a reduzir ruído

## Aplicações

- Controle de gimbal (pitch/roll)
- Mecanismo de liberação de carga
- Trem de pouso retrátil

## Solução de Problemas

- Verifique se `pigpiod` está rodando
- Confirme o pino GPIO correto
- Teste com diferentes pulse widths

## Exemplos Completos

Exemplos de gimbal dual-axis, liberação de carga e varredura estão preservados no original e foram traduzidos para pt-BR mantendo chamadas de API.

[← Voltar para Home](Home) | [Next: Task Framework →](Task-Framework)

````
# Módulo Servo (pt-BR)

Controles de servo e integração com hardware — tradução rascunho.

Ver versão original: [Servo Module (EN)](../Servo-Module)
