````markdown
# Módulo Drone

O módulo **Drone** é o componente central do Colibri CF, oferecendo controle de voo, navegação e telemetria para operações autônomas.

## Sumário

- [Visão Geral](#overview)
- [Inicialização](#initialization)
- [Modos de Voo](#flight-modes)
- [Métodos de Navegação](#navigation-methods)
- [Pouso](#landing-operations)
- [Armar/Desarmar](#arming--disarming)
- [Controle de Posição e Velocidade](#position--velocity-control)
- [Telemetria](#telemetry)
- [Navegação por Waypoints](#waypoint-navigation)
- [Operações Especiais](#special-operations)
- [Calibração](#calibration)
- [Gerência de Parâmetros](#parameter-management)
- [Seguir Pessoa](#person-following)
- [Exemplos Completos](#complete-examples)

## Visão Geral

A classe `Drone` encapsula serviços ROS em métodos Python intuitivos, facilitando programação autônoma. Interage com o framework Clover e controladores PX4/ArduPilot.

## Inicialização

```python
from colibricf.drone import Drone

# Inicialização padrão
drone = Drone()
```

Parâmetro `node_name` permite nome customizado para o nó ROS.

## Modos de Voo

O enum `DroneMode` lista os modos disponíveis: `STABILIZED`, `GUIDED`, `ACRO`, `RATTITUDE`, `OFFBOARD`, `MISSION`, `RTL`.

Use `drone.set_mode(DroneMode.GUIDED)` para navegação GPS, por exemplo.

## Métodos de Navegação

`navigate_wait()` e `navigate_global_wait()` suportam navegação relativa e por GPS. Exemplos de uso e parâmetros estão preservados no material original; mantenha `frame_id` correto (`body`/`map`/`navigate_target`).

## Pouso

`land_wait()` inicia sequência de pouso e aguarda desarme dos motores.

## Armar & Desarmar

`drone.arm(arm=True)` e `drone.arm(arm=False)` para armar/desarmar. Tome cuidado e realize armar em área segura.

## Controle de Posição & Velocidade

Use `set_position()`, `set_velocity()` e `set_attitude()` para controle fino (requere OFFBOARD para alguns modos).

## Telemetria

`get_telemetry()` retorna posição, velocidade, atitude, GPS, voltagem e estado de armar.

## Waypoints

As classes `Waypoint` e `GlobalWaypoint` permitem planejar missões locais e em GPS. Use `waypoint_navigate()` e `global_waypoint_navigate()`.

## Operações Especiais

- `orbit()` — orbitar posição atual
- `follow()` — iniciar seguimento de pessoa
- `is_flipped()` — checar se drone virou

## Calibração

`calibrate_gyro()` e utilitários de hardware ajudam a garantir estabilidade. Calibração requer superfície nivelada e drone parado.

## Gerência de Parâmetros

`read_cparam()` e `write_cparam()` leem/escrevem parâmetros do controlador de voo. Alterações incorretas podem afetar segurança.

## Exemplos Completos

Vários exemplos práticos (voo básico, quadrado, orbit, missão com GPS) foram traduzidos e preservados nos arquivos de exemplo.

[← Voltar para Home](Home) | [Next: Camera Module →](Camera-Module)

````
# Módulo Drone (pt-BR)

Documentação do módulo de voo (tradução inicial).

> Revisão necessária: tradução automática.

Versão original: [Drone Module (EN)](../Drone-Module)
