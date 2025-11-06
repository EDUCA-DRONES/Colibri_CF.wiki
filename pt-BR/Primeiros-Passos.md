```markdown
# Guia de Introdução ao Colibri Code Functions

Este guia vai te ajudar a instalar, configurar e executar sua primeira missão com um drone Colibri usando o Colibri Code Functions.

## Sumário

- [Pré-requisitos](#pré-requisitos)
- [Instalação](#instalação)
- [Montagem de Hardware](#montagem-de-hardware)
- [Configuração](#configuração)
- [Seu Primeiro Voo](#seu-primeiro-voo)
- [Próximos Passos](#próximos-passos)

## Pré-requisitos

Antes de instalar o Colibri Code Functions, certifique-se de ter:

### Requisitos de Hardware
- **Drone Colibri** (ou drone compatível com o framework Clover)
- **Raspberry Pi** (recomendado 3B+ ou 4) montado no drone
- **Módulo de Câmera** (Raspberry Pi Camera ou compatível)
- **MicroSD** (16GB ou maior, Classe 10 recomendada)
- **Fonte de alimentação** adequada para seu drone
- **Computador** para desenvolvimento e conexão com o drone

### Requisitos de Software
- **Sistema Operacional**: Raspbian/Ubuntu Linux (20.04 ou superior)
- **Python**: 3.7 ou superior
- **ROS**: Melodic ou Noetic
- **Framework Clover**: instalado e configurado

### Habilidades Necessárias
- Conhecimentos básicos de Python
- Noções de operação de drones
- Familiaridade com linha de comando (CLI)

## Instalação

### Passo 1: Instalar o Clover

Primeiro, verifique se o Clover está corretamente instalado no Raspberry Pi do drone. Siga o guia oficial:

🔗 [Clover Installation Guide](https://clover.coex.tech/en/installation.html)

Para verificar que o Clover está ativo, execute:

```bash
roscore &
roslaunch clover clover.launch
```

### Passo 2: Instalar Colibri Code Functions

Existem três maneiras de instalar o Colibri Code Functions:

#### Método 1: via pip (recomendado)

```bash
pip3 install colibricf
```

#### Método 2: a partir do GitHub

```bash
# Clonar o repositório
git clone https://github.com/EDUCA-DRONES/Colibri_CF.git

# Entrar na pasta
cd Colibri_CF

# Instalar o pacote
pip3 install .
```

#### Método 3: modo de desenvolvimento (editable)

```bash
# Clonar o repositório
git clone https://github.com/EDUCA-DRONES/Colibri_CF.git
cd Colibri_CF

# Instalar em modo editável
pip3 install -e .
```

### Passo 3: Verificar a Instalação

```bash
python3 -c "import colibricf; print('Colibri CF instalado com sucesso!')"
```

### Passo 4: Dependências opcionais (visão computacional)

```bash
# Para detecção de QR code
pip3 install pyzbar

# Para detecção/following de pessoas
pip3 install mediapipe

# Para metadados EXIF
pip3 install piexif
```

## Montagem de Hardware

### Montagem Física
1. Monte o drone conforme as instruções do fabricante
2. Fixe o Raspberry Pi no chassi
3. Conecte a câmera na porta CSI
4. Conecte servos nos pinos GPIO (se necessário)
5. Instale as hélices (verifique rotação correta)
6. Verifique a bateria

### Diagrama de Conexões

```
Raspberry Pi GPIO Connections:
┌─────────────────┐
│  Raspberry Pi   │
│                 │
│  GPIO 14 ───────┼─── Servo 1 (Signal)
│  GPIO 15 ───────┼─── Servo 2 (Signal)
│  GPIO 17 ───────┼─── Optional Servo
│  CSI Port ──────┼─── Camera Module
│  USB ───────────┼─── Flight Controller
└─────────────────┘
```

### Configurar a Câmera

Habilite a câmera no Raspberry Pi:

```bash
sudo raspi-config
# Interface Options → Camera → Enable
sudo reboot
```

Teste a câmera:

```bash
raspistill -o test.jpg
```

## Configuração

### Ambiente ROS

Adicione ao `~/.bashrc`:

```bash
# Configuração ROS
source /opt/ros/noetic/setup.bash  # ou melodic
source ~/catkin_ws/devel/setup.bash

# Configuração Clover
export ROS_HOSTNAME=192.168.11.1  # IP do Raspberry Pi
export ROS_MASTER_URI=http://192.168.11.1:11311
```

Aplicar alterações:

```bash
source ~/.bashrc
```

### Rede

Certifique-se de que o computador consegue comunicar com o drone:

```bash
# Testar ping
ping 192.168.11.1

# Testar conexão ROS
rostopic list
```

### Serviços Clover

Verifique se os serviços Clover estão ativos:

```bash
# Listar serviços ros
rosservice list | grep clover
```

Serviços esperados: `/get_telemetry`, `/navigate`, `/land`, `/set_position`, etc.

## Seu Primeiro Voo

### Segurança (LEIA ANTES)

Antes de voar:
- [ ] Área livre de pessoas/obstáculos
- [ ] Bateria carregada
- [ ] Hélices bem presas
- [ ] Controle de emergência disponível
- [ ] Controlador calibrado

### Script de Primeiro Voo

Crie `first_flight.py`:

```python
#!/usr/bin/env python3

import rospy
from colibricf.drone import Drone

# Inicializa o drone
drone = Drone()

print("Iniciando missão de primeiro voo...")

# Armar motores
print("Armando motores...")
drone.arm()
rospy.sleep(3)

# Decolar para 1 metro
print("Decolando para 1 metro...")
drone.navigate_wait(x=0, y=0, z=1.0, frame_id='body', auto_arm=True)

# Pairar
print("Pairando...")
rospy.sleep(5)

# Pousar
print("Pousando...")
drone.land_wait()

print("Missão completa!")
```

Executar:

```bash
chmod +x first_flight.py
python3 first_flight.py
```

## Próximos Passos

Depois que seu primeiro voo estiver funcionando, explore:

1. **[Módulo Drone](../Drone-Module)** — Controles avançados de voo
2. **[Task Framework](../Task-Framework)** — Criação de missões complexas
3. **[Módulo Câmera](../Camera-Module)** — Integre visão computacional
4. **[Exemplos e Tutoriais](../Examples-and-Tutorials)** — Mais exemplos práticos

## Obter Ajuda

Se encontrar problemas:

1. Consulte o [Guia de Resolução de Problemas](Troubleshooting)
2. Revise o [FAQ](FAQ)
3. Busque em [GitHub Issues](https://github.com/EDUCA-DRONES/Colibri_CF/issues)
4. Abra uma issue com informações detalhadas

---

**Boa voo! 🚁**

[← Voltar para Home](Home) | [Próximo: Drone Module →](Drone-Module)

```
# Primeiros Passos com Colibri Code Functions (pt-BR)

Guia passo a passo para instalar, configurar e executar sua primeira missão com Colibri.

> Tradução inicial automática — revise antes de publicar.

## Requisitos

- Raspberry Pi, Python 3.7+, ROS (Melodic/Noetic), Clover framework.

Para a documentação completa (em inglês), veja: [Getting-Started](../Getting-Started)
