````markdown
# Referência da API

Referência completa da API para todos os módulos do Colibri Code Functions.

## Sumário

- [API do Drone](#drone-api)
- [API da Câmera](#camera-api)
- [API do Servo](#servo-api)
- [API de Tasks](#task-api)
- [API de Visão Computacional](#computer-vision-api)

## API do Drone

### Classe: `Drone`

Classe principal para controle de voo do drone.

#### Construtor

```python
Drone(node_name="flight")
```

**Parâmetros:**
- `node_name` (str, opcional): Nome do nó ROS. Padrão: `"flight"`

#### Métodos de Navegação

##### `navigate_wait()`
```python
navigate_wait(x=0.0, y=0.0, z=0.0, yaw=float('nan'), speed=0.5, frame_id='body', auto_arm=True) -> None
```

Navega até a posição e aguarda a chegada.

**Parâmetros:**
- `x` (float): Coordenada X em metros
- `y` (float): Coordenada Y em metros
- `z` (float): Altura (altitude) em metros
- `yaw` (float): Ângulo yaw em radianos
- `speed` (float): Velocidade em m/s
- `frame_id` (str): Referência de quadro ('body', 'map', 'navigate_target')
- `auto_arm` (bool): Armar automaticamente se estiver desarmado

##### `navigate_global_wait()`
```python
navigate_global_wait(lat, lon, z=0.0, yaw=float('nan'), speed=0.5, frame_id='body', auto_arm=True) -> None
```

Navega usando coordenadas GPS.

**Parâmetros:**
- `lat` (float): Latitude em graus decimais
- `lon` (float): Longitude em graus decimais
- `z` (float): Altitude em metros
- `yaw` (float): Ângulo yaw em radianos
- `speed` (float): Velocidade em m/s
- `frame_id` (str): Referência de quadro
- `auto_arm` (bool): Armar automaticamente se necessário

##### `wait_arrival()`
```python
wait_arrival(tolerance=0.1) -> None
```

Aguarda até o drone alcançar o alvo.

**Parâmetros:**
- `tolerance` (float): Tolerância em metros

##### `waypoint_navigate()`
```python
waypoint_navigate(waypoints: List[Waypoint]) -> None
```

Navega por uma lista de waypoints locais.

**Parâmetros:**
- `waypoints` (List[Waypoint]): Lista de objetos Waypoint

##### `global_waypoint_navigate()`
```python
global_waypoint_navigate(waypoints: List[GlobalWaypoint]) -> None
```

Navega por waypoints em GPS.

**Parâmetros:**
- `waypoints` (List[GlobalWaypoint]): Lista de GlobalWaypoint

#### Métodos de Controle

##### `arm()`
```python
arm(arm=True) -> None
```

Arma ou desarma os motores.

**Parâmetros:**
- `arm` (bool): True para armar, False para desarmar

##### `land_wait()`
```python
land_wait() -> None
```

Pousa e aguarda até completar.

##### `set_position()`
```python
set_position(x, y, z, yaw=float('nan'), frame_id='body') -> None
```

Define posição alvo.

##### `set_velocity()`
```python
set_velocity(vx, vy, vz, frame_id='body') -> None
```

Define velocidade alvo.

##### `set_attitude()`
```python
set_attitude(roll, pitch, yaw, thrust) -> None
```

Define atitude e thrust.

##### `set_yaw()`
```python
set_yaw(yaw, frame_id='body') -> None
```

Define ângulo yaw.

##### `set_mode()`
```python
set_mode(mode: DroneMode) -> None
```

Define o modo de voo.

**Parâmetros:**
- `mode` (DroneMode): Valor do enum de modo de voo

#### Métodos de Telemetria

##### `get_telemetry()`
```python
get_telemetry(frame_id='body') -> TelemetryData
```

Obtém telemetria atual.

**Parâmetros:**
- `frame_id` (str): Referência de quadro

**Retorna:** Objeto com campos:
- `x`, `y`, `z` (float): Posição
- `vx`, `vy`, `vz` (float): Velocidade
- `roll`, `pitch`, `yaw` (float): Atitude
- `lat`, `lon`, `alt` (float): GPS
- `battery_voltage` (float): Voltagem da bateria
- `armed` (bool): Estado de armar

#### Métodos Utilitários

##### `get_distance()`
```python
get_distance(x1, y1, z1, x2, y2, z2) -> float
```

Calcula distância Euclidiana 3D.

**Retorna:** Distância em metros

##### `haversine_distance()`
```python
haversine_distance(lat1, lon1, lat2, lon2, radius=6371000) -> float
```

Calcula distância entre coordenadas GPS.

**Retorna:** Distância em metros

##### `orbit()`
```python
orbit(radius=0.6, speed=0.3) -> None
```

Faz o drone orbitar a posição atual.

**Parâmetros:**
- `radius` (float): Raio do orbit em metros
- `speed` (float): Velocidade angular em rad/s

##### `is_flipped()`
```python
is_flipped() -> bool
```

Verifica se o drone está de cabeça para baixo.

**Retorna:** True se estiver virado

##### `follow()`
```python
follow() -> None
```

Inicia modo de seguir pessoa.

#### Métodos de Calibração

##### `calibrate_gyro()`
```python
calibrate_gyro() -> bool
```

Calibra o giroscópio.

**Retorna:** True se bem-sucedido

##### `toggle_aruco()`
```python
toggle_aruco() -> None
```

Ativa/desativa detecção de marcadores ArUco.

##### `toggle_optical_flow()`
```python
toggle_optical_flow() -> None
```

Ativa/desativa optical flow.

#### Métodos de Parâmetros

##### `read_cparam()`
```python
read_cparam(param_name: str) -> float
```

Lê parâmetro do controlador de voo.

**Retorna:** Valor do parâmetro ou NaN

##### `write_cparam()`
```python
write_cparam(param_name: str, value: float) -> bool
```

Escreve parâmetro do controlador de voo.

**Retorna:** True se bem-sucedido

### Classe: `Waypoint`

Waypoint em coordenadas locais.

```python
Waypoint(x: float, y: float, z: float)
```

**Atributos:**
- `x` (float): Coordenada X
- `y` (float): Coordenada Y
- `z` (float): Altitude

### Classe: `GlobalWaypoint`

Waypoint em coordenadas GPS.

```python
GlobalWaypoint(lat: float, lon: float, alt: float)
```

**Atributos:**
- `lat` (float): Latitude
- `lon` (float): Longitude
- `alt` (float): Altitude

### Enum: `DroneMode`

Enumeração de modos de voo.

```python
class DroneMode(enum.Enum):
    STABILIZED = "STABILIZED"
    GUIDED = "GUIDED"
    ACRO = "ACRO"
    RATTITUDE = "RATTITUDE"
    OFFBOARD = "OFFBOARD"
    MISSION = "AUTO.MISSION"
    RTL = "RTL"
```

## API da Câmera

### Classe: `Camera`

Controle da câmera e captura de imagens.

#### Construtor

```python
Camera()
```

#### Métodos

##### `retrieve_cv_frame()`
```python
retrieve_cv_frame() -> numpy.ndarray
```

Captura um frame.

**Retorna:** Imagem OpenCV (formato BGR)

##### `save_image()`
```python
save_image(path: str) -> None
```

Salva imagem com dados GPS em EXIF.

**Parâmetros:**
- `path` (str): Diretório de destino

##### `read_qrcode()`
```python
read_qrcode() -> None
```

Inicia detecção contínua de QR code (bloqueante).

##### `draw_face()`
```python
draw_face() -> None
```

Inicia visualização de detecção de faces (bloqueante).

## API do Servo

### Classe: `Servo`

Controle de servos.

#### Construtor

```python
Servo(gpio: int)
```

**Parâmetros:**
- `gpio` (int): Número do pino GPIO

#### Métodos

##### `pwm_neutral()`
```python
pwm_neutral(sleep=0.5) -> None
```

Move para posição neutra (1500µs).

##### `pwm_high()`
```python
pwm_high(sleep=0.5) -> None
```

Move para posição alta (2000µs).

##### `pwm_low()`
```python
pwm_low(sleep=0.5) -> None
```

Move para posição baixa (500µs).

##### `set_pulsewidth()`
```python
set_pulsewidth(pulsewidth: int, sleep=0.5) -> None
```

Define pulse width personalizado.

## API de Tasks

### Classe: `Task`

Classe base para missões.

#### Construtor

```python
Task(gpio: Union[int, None] = None)
```

**Parâmetros:**
- `gpio` (int, opcional): Pino GPIO do servo

#### Atributos

- `drone` (Drone): Instância compartilhada do drone
- `camera` (Camera): Instância compartilhada da câmera
- `servo` (Servo, opcional): Instância de servo se gpio fornecido

#### Métodos Abstratos

##### `mission()`
```python
@abstractmethod
def mission(self) -> None
```

Deve ser implementado pelas subclasses.

#### Métodos

##### `run()`
```python
run() -> None
```

Executa a missão com tratamento de erros.

##### `change_servo_pin()`
```python
change_servo_pin(gpio: int) -> None
```

Muda o pino do servo.

##### `return_to_launch_confirm()`
```python
return_to_launch_confirm() -> None
```

Solicita confirmação do usuário para retornar ao local de lançamento.

## API de Visão Computacional

### Módulo: `colibricf.cv.face_detect`

#### Função: `detectFace()`
```python
detectFace(frame) -> list
```

Detecta faces em imagem.

**Parâmetros:**
- `frame` (numpy.ndarray): Imagem em escala de cinza

**Retorna:** Lista de tuplas (x, y, w, h)

### Módulo: `colibricf.cv.qrcode`

Detecção de QR code (usado por `Camera.read_qrcode()`).

### Módulo: `colibricf.cv.follow`

Seguimento de pessoa (usado por `Drone.follow()`).

---

## Tipos

```python
from typing import List, Union
import numpy as np

# Tipos comuns
Position = tuple[float, float, float]  # (x, y, z)
GPSCoordinate = tuple[float, float]     # (lat, lon)
Image = np.ndarray                       # Imagem OpenCV
```

---

## Ver Também

- [Módulo Drone](Drone-Module) - Documentação detalhada do drone
- [Módulo Câmera](Camera-Module) - Guia de uso da câmera
- [Módulo Servo](Servo-Module) - Guia de controle de servos
- [Task Framework](Task-Framework) - Criação de tarefas

[← Voltar para Home](Home)

````
# Referência da API (pt-BR)

Referência completa das classes e métodos de Colibri Code Functions — versão traduzida (rascunho).

> Tradução inicial automática — conferir assinaturas e exemplos.

Veja a versão original: [API Reference (EN)](../API-Reference)
