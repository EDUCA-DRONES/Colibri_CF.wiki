````markdown
# Framework de Tarefas

O **Framework de Tarefas** fornece uma abordagem estruturada para criar missões autônomas de drone com tratamento de erros embutido, gerenciamento de recursos e pouso automático em caso de falhas.

## Sumário

- [Visão Geral](#overview)
- [Arquitetura](#architecture)
- [Criando Tarefas](#creating-tasks)
- [Execução de Tarefas](#task-execution)
- [Tratamento de Erros](#error-handling)
- [Integração com Servos](#servo-integration)
- [Boas Práticas](#best-practices)
- [Templates de Missão](#mission-templates)
- [Exemplos Completos](#complete-examples)

## Visão Geral

O framework de tarefas simplifica o desenvolvimento de missões ao prover:

- **Gerenciamento automático de recursos**: inicializa `drone`, `camera` e `servo` quando necessário
- **Tratamento de erros**: captura exceções e garante pouso seguro
- **Interrupção por teclado**: shutdown gracioso ao pressionar Ctrl+C
- **API limpa**: classe base abstrata para implementação de missões
- **Reusabilidade**: componentes modulares e reutilizáveis

## Arquitetura

### Padrão de Classe Abstrata

A classe `Task` usa o padrão de Abstract Base Class (ABC) do Python para forçar a implementação do método `mission()`:

```python
from abc import ABC, abstractmethod

class Task(ABC):
    @abstractmethod
    def mission(self):
        """Deve ser implementado pelas subclasses"""
        raise Exception("Implementação necessária.")
```

**Benefícios:**
- Obriga a implementação da lógica da missão
- Garante estrutura consistente
- Facilita reuso de código
- Simplifica tratamento de erros

### Recursos Compartilhados

Todas as tarefas compartilham instâncias de `drone` e `camera` para evitar conflitos de nós ROS e economizar recursos:

```python
class Task(ABC):
    drone = Drone()      # Instância única de drone para todas as tasks
    camera = Camera()    # Instância única de câmera
```

## Criando Tarefas

### Tarefa Mínima

```python
from colibricf.task import Task
import rospy

class SimpleFlight(Task):
    """Missão básica: decolar e pousar"""
    
    def mission(self):
        print("Iniciando voo simples")
        
        # Armar e decolar
        self.drone.arm()
        rospy.sleep(3)
        self.drone.navigate_wait(z=1.0, auto_arm=True)
        
        # Pairar
        rospy.sleep(5)
        
        print("Missão finalizada!")

# Execução
task = SimpleFlight()
task.run()
```

### Tarefa com Parâmetros

```python
from colibricf.task import Task
import rospy

class HeightFlight(Task):
    """Decola até uma altitude especificada"""
    
    def __init__(self, altitude=1.0, hover_time=5):
        super().__init__()
        self.altitude = altitude
        self.hover_time = hover_time
    
    def mission(self):
        print(f"Decolando para {self.altitude}m")
        
        self.drone.arm()
        rospy.sleep(3)
        self.drone.navigate_wait(z=self.altitude, auto_arm=True)
        
        print(f"Pairando por {self.hover_time} segundos")
        rospy.sleep(self.hover_time)
        
        print("Concluído!")

# Execução com parâmetros
task = HeightFlight(altitude=2.5, hover_time=10)
task.run()
```

### Tarefa com Servo

```python
from colibricf.task import Task
import rospy

class GimbalTest(Task):
    """Testa movimento do gimbal"""
    
    def __init__(self):
        super().__init__(gpio=14)  # Inicializa servo no GPIO 14
    
    def mission(self):
        # Armar e decolar
        self.drone.arm()
        rospy.sleep(3)
        self.drone.navigate_wait(z=2.0, auto_arm=True)
        
        # Testar gimbal
        print("Testando posições do gimbal...")
        self.servo.pwm_low(sleep=1.0)
        self.servo.pwm_neutral(sleep=1.0)
        self.servo.pwm_high(sleep=1.0)
        self.servo.pwm_neutral(sleep=1.0)
        
        print("Teste do gimbal concluído!")

task = GimbalTest()
task.run()
```

## Execução de Tarefas

### Método `run()`

O `run()` fornece tratamento automático de erros e garante pouso seguro:

```python
def run(self):
    try:
        self.mission()
    except KeyboardInterrupt:
        print("warning: aborting task")
    except Exception as e:
        print(f"ERROR: {e}")
    finally:
        print('note: landing')
        self.drone.land_wait()
```

Fluxo:
1. Executa `mission()`
2. Captura KeyboardInterrupt (Ctrl+C)
3. Captura outras exceções
4. **Sempre** pousa no bloco `finally`

### Chamada Direta (não recomendada)

Evite chamar `mission()` diretamente, pois não há tratamento automático de erros:

```python
task = MyTask()
task.mission()  # ⚠️ Sem pouso automático em caso de erro

# Use em vez disso:
task = MyTask()
task.run()  # ✅ Pouso automático em caso de erro
```

## Tratamento de Erros

### Recuperação Automática

O framework garante que, mesmo em caso de falhas, o drone pousará com segurança:

```python
class RiskyMission(Task):
    def mission(self):
        self.drone.arm()
        rospy.sleep(3)
        self.drone.navigate_wait(z=2.0, auto_arm=True)
        
        # Se isto falhar, o drone ainda pousa com segurança
        result = some_risky_operation()

task = RiskyMission()
task.run()  # Drone pousa mesmo se ocorrer exceção
```

### Tratamento Customizado

Você pode capturar exceções específicas dentro de `mission()` e reagir adequadamente:

```python
class SmartMission(Task):
    def mission(self):
        try:
            self.drone.arm()
            rospy.sleep(3)
            self.drone.navigate_wait(z=2.0, auto_arm=True)
            
            # Operação que pode falhar
            self.complex_operation()
            
        except ValueError as e:
            print(f"Value error occurred: {e}")
            # Retornar para posição segura
            self.drone.navigate_wait(x=0, y=0, z=2.0)
        
        except Exception as e:
            print(f"Unexpected error: {e}")
            # run() lidará com o pouso
            raise

task = SmartMission()
task.run()
```

### Keyboard Interrupt

Missões longas podem ser interrompidas pelo usuário com Ctrl+C e o `run()` cuidará do pouso seguro.

## Integração com Servos

### Troca de Pino do Servo

```python
class MultiServoTask(Task):
    def __init__(self):
        super().__init__(gpio=14)  # Começa com GPIO 14
    
    def mission(self):
        # Usa GPIO 14
        self.servo.pwm_neutral()
        
        # Troca para outro servo
        self.change_servo_pin(gpio=17)
        self.servo.pwm_neutral()

task = MultiServoTask()
task.run()
```

### Tarefa sem Servo

```python
class NoServoTask(Task):
    def __init__(self):
        super().__init__(gpio=None)  # Sem servo
    
    def mission(self):
        # Apenas operações com drone e câmera
        self.drone.navigate_wait(z=1.0, auto_arm=True)
        frame = self.camera.retrieve_cv_frame()

task = NoServoTask()
task.run()
```

## Boas Práticas

1. Use nomes de classes descritivos (ex.: `PerimeterSurvey`, `PayloadDelivery`).
2. Adicione documentação clara (docstrings) e parâmetros na classe.
3. Use mensagens de progresso para rastrear etapas da missão.
4. Desenhe missões de forma modular (preflight, takeoff, execute, return).
5. Configure timeouts de segurança quando necessário.

## Templates de Missão

Fornece templates prontos como `SurveyMission`, `PhotographyMission` e `InspectionMission` — exemplos detalhados e completos estão preservados para referência e uso direto.

## Exemplos Completos

Inclui missões como `DeliveryMission` e `MultiStageMission` — veja os exemplos originais para fluxos completos, uso de servo, geração de waypoints e tratamento de etapas.

---

## Ver Também

[← Voltar para Home](Home) | [Próximo: Computer Vision →](Computer-Vision)

````
# Framework de Tarefas (pt-BR)

Estrutura para criação de missões autônomas — tradução inicial.

Ver original em inglês: [Task Framework (EN)](../Task-Framework)
