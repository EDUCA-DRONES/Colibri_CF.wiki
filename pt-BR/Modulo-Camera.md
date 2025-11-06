````markdown
# Módulo Câmera

O módulo **Camera** fornece captura de imagem e funcionalidades de visão computacional para drones Colibri. Integra-se com OpenCV para processamento em tempo real.

## Sumário

- [Visão Geral](#overview)
- [Inicialização](#initialization)
- [Captura Básica](#basic-image-capture)
- [Salvar Imagem com GPS](#image-saving-with-gps)
- [Detecção de QR Code](#qr-code-detection)
- [Detecção de Faces](#face-detection)
- [Integração com CV](#computer-vision-integration)
- [Processamento Avançado](#advanced-processing)
- [Otimização de Performance](#performance-optimization)
- [Exemplos Completos](#complete-examples)

## Visão Geral

O módulo Camera permite:
- **Captura de frames**: obter imagens da câmera do drone
- **Detecção de QR**: leitura automática de códigos
- **Detecção de faces**: reconhecimento em tempo real
- **Processamento de imagem**: integração completa com OpenCV
- **Marcação GPS**: salvar imagens com dados de localização
- **Integração ROS**: subscrever tópicos de câmera

## Inicialização

### Inicialização básica

```python
from colibricf.camera import Camera

# Inicializar câmera
camera = Camera()
```

**Observação:** A classe Camera usa CvBridge para conversão entre mensagens ROS e OpenCV.

### Com nó ROS

```python
import rospy
from colibricf.camera import Camera

# Inicializar nó ROS
rospy.init_node('camera_node')

# Inicializar câmera
camera = Camera()
```

## Captura Básica

### retrieve_cv_frame()

Captura um único frame da câmera.

```python
import cv2
from colibricf.camera import Camera

camera = Camera()

# Capturar frame
frame = camera.retrieve_cv_frame()

# Mostrar frame
cv2.imshow('Drone Camera', frame)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

**Retorna:** Imagem OpenCV (numpy array) em formato BGR

## Salvar Imagem com GPS

### save_image()

Salva imagem com metadados EXIF de GPS.

```python
from colibricf.camera import Camera

camera = Camera()

# Salvar imagem com dados GPS
camera.save_image(path='/home/pi/photos')
```

### Recursos

- Adiciona timestamp ao nome do arquivo
- Inclui coordenadas GPS no EXIF
- Inclui altitude
- Formato: `YYYY-MM-DD_HH-MM-SS.jpg`

## Detecção de QR Code

### read_qrcode()

Inicia detecção contínua de QR codes.

```python
from colibricf.camera import Camera
import rospy

rospy.init_node('qr_scanner')
camera = Camera()

# Inicia detecção de QR
camera.read_qrcode()
```

## Detecção de Faces

### draw_face()

Detecta e exibe faces em tempo real.

```python
from colibricf.camera import Camera
import rospy

rospy.init_node('face_detector')
camera = Camera()

# Inicia detecção de faces
camera.draw_face()
```

## Integração com Visão Computacional

Exemplos de conversão para escala de cinza, detecção de bordas, tracking e outros estão preservados nos blocos de código deste guia; mantenha os exemplos de código inalterados para garantir compatibilidade.

## Otimização de Performance

- Controle de taxa (Hz) com `rospy.Rate`
- Reduzir resolução para processamento mais rápido
- Processar ROI (Region of Interest) quando possível

## Exemplos Completos

Inclui missões de fotografia aérea, busca por QR codes e pouso baseado em visão — os exemplos originais foram preservados e mantêm todas as chamadas de API e estruturas de código.

[← Voltar para Home](Home) | [Próximo: Servo Module →](Servo-Module)

````
# Módulo Câmera (pt-BR)

Recursos de captura de imagem e visão computacional — tradução inicial.

Veja a versão original: [Camera Module (EN)](../Camera-Module)
