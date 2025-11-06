````markdown
# Perguntas Frequentes (FAQ)

Perguntas comuns sobre Colibri Code Functions.

## Questões Gerais

### O que é Colibri Code Functions?

Uma biblioteca Python que facilita programação de drones usando o framework Clover, abstraindo serviços ROS em métodos simples.

### Preciso de um drone Colibri?

O library é otimizado para Colibri, mas funciona com qualquer drone que rode Clover (Raspberry Pi + PX4/ArduPilot).

### Colibri CF vs Clover

- **Clover**: framework ROS que fornece serviços de baixo nível
- **Colibri CF**: wrapper Python que simplifica essa API

## Instalação e Requisitos

### Requisitos mínimos

- Raspberry Pi 3B+/4
- Controlador de voo compatível (PX4/ArduPilot)
- Python 3.7+
- ROS (Melodic/Noetic)
- Clover framework

### Rodar em simulação

Sim — com ROS, Clover sim e Gazebo instalados.

## Controle de Voo

### Quais sistemas de referência existem?

- `'body'`: relativo ao drone
- `'map'`: relativo ao ponto de decolagem
- `'navigate_target'`: relativo ao último target de navegação

### Posso voar em ambientes fechados?

Sim, usando optical flow e/ou marcadores ArUco para posicionamento preciso.

## Câmera e Visão Computacional

### Resolução da câmera

Depende do módulo (ex.: Camera v2). OpenCV normalmente usa 640×480 por padrão.

### Várias câmeras?

Sim — criar tópicos adicionais e ajustar `camera.py` para subscrever mais de um tópico.

## Task Framework

### É obrigatório usar Task?

Não, mas é recomendado — provê tratamento de erros, aterrissagem segura e estrutura clara.

## Controle de Servo

### Quantos servos posso controlar?

Depende dos GPIO disponíveis; recomenda-se usar fonte externa para múltiplos servos.

## Segurança e Regulamentação

### É seguro voar autonomamente?

Pode ser, com testes controlados, monitoramento de bateria, e possibilidade de controle manual.

### Preciso de licença?

Depende do país e do uso (comercial vs recreativo). Verifique regulamentação local.

## Desenvolvimento

### Quero contribuir

Leia o guia em [Contributing](Contributing). Relate bugs no GitHub com logs e passos para reproduzir.

---

[← Voltar para Home](Home) | [Next: Contributing →](Contributing)

````
# Perguntas Frequentes (FAQ) (pt-BR)

Perguntas comuns sobre Colibri Code Functions — rascunho de tradução.

Ver versão original: [FAQ (EN)](../FAQ)
