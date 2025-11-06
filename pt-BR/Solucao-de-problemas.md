````markdown
# Guia de Solução de Problemas

Problemas comuns e soluções para Colibri Code Functions.

## Sumário

- [Instalação](#installation-issues)
- [Conexão](#connection-problems)
- [Voo](#flight-issues)
- [Câmera](#camera-problems)
- [Servos](#servo-issues)
- [ROS](#ros-problems)
- [Performance](#performance-issues)

## Instalação

### "ModuleNotFoundError: No module named 'colibricf'"

Verifique instalação, versão do Python e reinstale via `pip3 install -e .` se necessário.

### "ImportError: No module named 'rospy'"

Provavelmente ROS não está instalado ou não foi sourced. Execute `source /opt/ros/noetic/setup.bash` (ou melodic) e verifique.

## Problemas de Conexão

Verifique rede, `ROS_MASTER_URI`, tópicos ROS e serviços do Clover. Reinicie serviços no Raspberry Pi se preciso.

## Problemas de Voo

- Drone não arma: verifique bateria, calibração e modos
- Deriva: calibrar sensores, habilitar optical flow ou ArUco
- Comandos de navegação ignorados: verifique `frame_id` e se está armado

## Problemas de Câmera

- "Camera not found": ative câmera em `raspi-config`, teste com `raspistill` e verifique tópicos ROS
- Face/Qr não detectados: checar iluminação, qualidade da imagem e instalar dependências (pyzbar, mediapipe)

## Problemas com Servos

- `pigpiod` deve estar rodando
- Verifique alimentação e pino GPIO
- Para jitter: capacitor e alimentação dedicada

## Problemas ROS

- `roscore` deve estar rodando
- Se nó já existe, mate com `rosnode kill /name` ou use nome de nó único

## Performance

- Queda de FPS: reduzir resolução, usar tópico throttled, processar ROI
- Uso alto de CPU: otimizar algoritmo, reduzir taxa

## Ajuda Adicional

Consulte GitHub Issues, logs (journalctl e logs ROS) e a documentação do Clover.

[← Voltar para Home](Home) | [Next: FAQ →](FAQ)

````
# Solução de Problemas (pt-BR)

Guia com soluções para problemas comuns — tradução inicial.

Ver versão original: [Troubleshooting (EN)](../Troubleshooting)
