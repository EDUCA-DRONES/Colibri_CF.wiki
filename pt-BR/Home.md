```markdown
# Colibri Code Functions — Wiki (pt-BR)

Bem-vindo à documentação do **Colibri Code Functions** em Português (Brasil)! Este repositório contém guias, exemplos e referência da API para programar e controlar drones Colibri usando o framework Clover.

## 📖 Sobre

Colibri Code Functions é uma biblioteca Python que facilita a programação de drones, oferecendo uma interface intuitiva para operações autônomas de voo. Construída sobre o framework Clover, ela abstrai serviços ROS complexos em métodos Python simples de usar.

**Principais recursos:**
- 🚁 Controle simplificado do voo
- 📷 Visão computacional e processamento de imagens
- 🎮 Controle de servos para gimbals e cargas
- 🎯 Framework de tarefas para missões
- 🤖 Capacidades de IA (detecção de faces, seguimento de pessoas)

## 🚀 Links rápidos

### Introdução
- **[Guia de Introdução](Getting-Started)** — Instalação, configuração e seu primeiro voo
- **[Exemplos e Tutoriais](Examples-and-Tutorials)** — Exemplos práticos e casos de uso
- **[Referência da API](API-Reference)** — Assinaturas de métodos e parâmetros

### Módulos Principais
- **[Módulo Drone](Drone-Module)** — Controle de voo, navegação e telemetria
- **[Módulo Câmera](Camera-Module)** — Captura e processamento de imagens
- **[Módulo Servo](Servo-Module)** — Controle de servos de hardware
- **[Task Framework](Task-Framework)** — Planejamento e execução de missões

### Tópicos Avançados
- **[Visão Computacional](Computer-Vision)** — Detecção de faces, QR codes e rastreamento de objetos
- **[Resolução de Problemas](Troubleshooting)** — Problemas comuns e soluções
- **[FAQ](FAQ)** — Perguntas frequentes

### Desenvolvimento
- **[Guia de Contribuição](Contributing)** — Como contribuir para o projeto

## 🎯 Exemplo Rápido

```python
from colibricf.drone import Drone
import rospy

# Inicializa o drone
drone = Drone()

# Armar e decolar
drone.arm()
rospy.sleep(3)
drone.navigate_wait(z=1.5, auto_arm=True)

# Pairar por 5 segundos
rospy.sleep(5)

# Pousar
drone.land_wait()
```

## 📦 Instalação

```bash
# Instalar via pip
pip3 install colibricf

# Ou instalar a partir da fonte
git clone https://github.com/EDUCA-DRONES/Colibri_CF.git
cd Colibri_CF
pip3 install -e .
```

## 🎓 Caminho de Aprendizado

### Para iniciantes
1. Comece com o [Guia de Introdução](Getting-Started)
2. Leia a documentação do [Módulo Drone](Drone-Module)
3. Experimente os [Exemplos e Tutoriais](Examples-and-Tutorials)

### Para usuários intermediários
1. Explore o [Task Framework](Task-Framework)
2. Aprenda sobre o [Módulo Câmera](Camera-Module)
3. Estude o [Guia de Visão Computacional](Computer-Vision)

### Para usuários avançados
1. Revise a [Referência da API](API-Reference)
2. Entenda o [Módulo Servo](Servo-Module) para hardware customizado
3. Contribua via [Guia de Contribuição](Contributing)

## 🛠️ Requisitos do Sistema

- **Hardware**: Drone Colibri com Raspberry Pi (ou compatível)
- **SO**: Linux (Raspbian/Ubuntu recomendado)
- **Python**: 3.7 ou superior
- **Framework**: Clover instalado e configurado
- **ROS**: ROS Melodic ou Noetic

## 📝 Estrutura do Projeto

```
colibricf/
├── drone.py          # Módulo principal de controle de voo
├── camera.py         # Captura e processamento de imagens
├── servo.py          # Controle de servos
├── task.py           # Framework de missões
└── cv/               # Utilitários de visão computacional
    ├── face_detect.py
    ├── follow.py
    └── qrcode.py
```

## 🤝 Comunidade e Suporte

- **Repositório GitHub**: [EDUCA-DRONES/Colibri_CF](https://github.com/EDUCA-DRONES/Colibri_CF)
- **Issues**: reporte bugs e solicite features em [GitHub Issues](https://github.com/EDUCA-DRONES/Colibri_CF/issues)
- **Licença**: MIT License

## 🔗 Recursos Externos

- [Documentação Clover](https://clover.coex.tech/en/)
- [Documentação ROS](http://wiki.ros.org/)
- [Documentação OpenCV](https://docs.opencv.org/)

## ⚠️ Aviso de Segurança

Sempre siga boas práticas de segurança ao operar drones:
- Teste em ambiente controlado
- Mantenha distância de pessoas e obstáculos
- Tenha um controle manual de emergência disponível
- Siga as leis locais sobre uso de drones
- Nunca voe sobre multidões ou áreas restritas

---

**Desenvolvido por:** Educa Drones Team
**Versão:** 1.1.4
**Última atualização:** 2025

[Começar a aprender →](Getting-Started)

```# Colibri Code Functions — Início (pt-BR)

Bem-vindo à documentação do **Colibri Code Functions** (versão em Português — Brasil).

Esta é uma tradução inicial da documentação; revise o conteúdo para garantir precisão técnica.

## Sobre

O Colibri Code Functions é uma biblioteca Python que simplifica a programação de drones, fornecendo uma interface intuitiva para operações autônomas. Baseada no framework Clover, abstrai serviços ROS complexos em métodos Python fáceis de usar.

## Links rápidos

- [Guia de Introdução](Getting-Started)
- [Exemplos e Tutoriais](Examples-and-Tutorials)
- [Referência da API](API-Reference)

---

Nota: esta tradução é um rascunho automático. Verifique termos técnicos e exemplos de código.
