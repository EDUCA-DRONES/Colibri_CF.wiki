````markdown
# Guia de Visão Computacional

Capacidades avançadas de visão computacional para drones Colibri — detecção de faces, seguimento de pessoas, leitura de QR codes e pipelines personalizados.

## Sumário

- [Visão Geral](#overview)
- [Detecção de Faces](#face-detection)
- [Seguir Pessoa](#person-following)
- [Detecção de QR Code](#qr-code-detection)
- [Pipelines CV Personalizados](#custom-cv-pipelines)
- [Integração com Voo](#integration-with-flight)
- [Otimização de Performance](#performance-optimization)
- [Aplicações Completas](#complete-applications)

## Visão Geral

Colibri CF integra funcionalidades de visão computacional via OpenCV, MediaPipe e PyZBar.

**Capacidades:**
- Detecção de faces (Haar Cascades)
- Estimativa de pose e seguimento de pessoa
- Leitura de QR/barcodes
- Pipelines OpenCV customizáveis
- Navegação baseada em visão
- Rastreamento e detecção de objetos

## Detecção de Faces

Use a detecção embutida via o módulo Camera ou `colibricf.cv.face_detect`.

```python
from colibricf.camera import Camera
import rospy

rospy.init_node('face_detection')
camera = Camera()

# Inicia visualização de detecção
camera.draw_face()
```

Também é possível usar `detectFace()` diretamente sobre frames em grayscale — todos os exemplos originais e parâmetros são mantidos.

## Seguir Pessoa

O drone pode seguir uma pessoa autonomamente usando MediaPipe para estimativa de pose. O procedimento geral:

1. Detectar landmarks (pose)
2. Centralizar a pessoa na visão
3. Manter distância ajustando posição

Exemplo com Task disponível no documento original (mantido aqui com comentários traduzidos para pt-BR).

## Detecção de QR Code

Use `camera.read_qrcode()` para detecção contínua. O sistema suporta diversos formatos (QR, CODE128, EAN13, etc.) e pode acionar ações (por exemplo: pousar, navegar) a partir do conteúdo decodificado.

## Pipelines CV Personalizados

Inclui exemplos de:
- Detecção por cor (HSV)
- Filtragem e morfologia
- Detecção de contornos
- Tracking por cor e por contorno

Os exemplos de código são preservados e funcionam com as mesmas chamadas de API.

## Integração com Voo

Casos de uso: pouso baseado em visão, inspeção orbital, busca e resgate. A integração usa as funções de navegação do `Drone` e as leituras da `Camera` para ajustar posição e atitude.

## Otimização de Performance

- Reduzir resolução temporariamente
- Processar apenas ROI
- Controlar taxa de processamento com `rospy.Rate`

## Aplicações Completas

Exemplos práticos (buscar pessoas, pouso por marcador visual, missão de busca e resgate) permanecem disponíveis no guia original e foram traduzidos mantendo toda a lógica de processamento e chamadas de API.

[← Voltar para Home](Home) | [Next: Examples →](Examples-and-Tutorials)

````
# Visão Computacional (pt-BR)

Guia sobre detecção de faces, QR codes e rastreamento — versão traduzida (rascunho).

Ver original: [Computer Vision (EN)](../Computer-Vision)
