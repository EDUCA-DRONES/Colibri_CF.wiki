```markdown
# Contribuindo para o Colibri Code Functions (pt-BR)

Obrigado pelo interesse em contribuir com o Colibri Code Functions! Este guia vai te ajudar a começar.

## Sumário

- [Código de Conduta](#codigo-de-conduta)
- [Como Posso Contribuir?](#como-posso-contribuir)
- [Configuração do Ambiente de Desenvolvimento](#configuracao-do-ambiente-de-desenvolvimento)
- [Padrões de Código](#padr%C3%B5es-de-c%C3%B3digo)
- [Processo de Pull Request](#processo-de-pull-request)
- [Testes](#testes)
- [Documentação](#documentacao)

## Código de Conduta

### Nosso Compromisso

Queremos oferecer uma comunidade acolhedora e inspiradora para todos. Seja respeitoso e construtivo nas interações.

### Comportamento Esperado

- Use linguagem inclusiva e acolhedora
- Respeite pontos de vista diferentes
- Aceite críticas construtivas com educação
- Foque no que é melhor para a comunidade
- Tenha empatia com as outras pessoas

## Como Posso Contribuir?

### Reportando Bugs

Antes de abrir um relatório de bug:
1. Verifique issues existentes para evitar duplicatas
2. Colete informações sobre o bug
3. Forneça uma descrição detalhada

Um bom relatório de bug deve conter:

```markdown
**Descrição**
Descrição clara do problema

**Como Reproduzir**
1. Passo 1
2. Passo 2
3. Ver o erro

**Comportamento Esperado**
O que deveria acontecer

**Comportamento Atual**
O que aconteceu de fato

**Ambiente**
- SO: Ubuntu 20.04
- Versão do Python: 3.8.10
- Versão do ROS: Noetic
- Versão do Colibri CF: 1.1.4
- Hardware: Raspberry Pi 4

**Mensagens de Erro**
```
Cole aqui a mensagem completa de erro
```

**Exemplo de Código**
```python
# Código mínimo para reproduzir
from colibricf.drone import Drone
# ...
```
```

### Sugerindo Funcionalidades

Pedidos de funcionalidade são bem-vindos! Por favor:
1. Verifique se a funcionalidade já existe ou está planejada
2. Explique o caso de uso e os benefícios
3. Forneça exemplos quando possível

Exemplo de bom request de feature:

```markdown
**Descrição da Funcionalidade**
Breve descrição

**Caso de Uso**
Por que é necessária? Que problema resolve?

**Solução Proposta**
Como deve funcionar?

**Exemplo de Uso**
```python
# Como a feature seria usada
drone.new_feature(param=value)
```

**Alternativas Consideradas**
Outras formas de alcançar o mesmo objetivo
```

### Contribuindo com Código

Contribuições de código são bem-vindas. Você pode contribuir com:

- Correções de bugs
- Novas funcionalidades
- Melhorias de performance
- Refatoração de código
- Aumento da cobertura de testes
- Melhoria de documentação

## Configuração do Ambiente de Desenvolvimento

### 1. Fork e Clone

```bash
# Faça o fork do repositório no GitHub primeiro
# Em seguida clone o seu fork
git clone https://github.com/YOUR_USERNAME/Colibri_CF.git
cd Colibri_CF
```

### 2. Preparar o Ambiente

```bash
# Crie um ambiente virtual (recomendado)
python3 -m venv venv
source venv/bin/activate

# Instale o pacote em modo desenvolvimento
pip3 install -e .

# Instale dependências de desenvolvimento
pip3 install pytest black flake8
```

### 3. Crie uma Branch

```bash
# Crie uma branch para sua feature/correção
git checkout -b feature/nome-da-feature
# ou
git checkout -b fix/descricao-do-bug
```

**Nomeclatura de Branch:**
- `feature/nome-da-feature` - novas funcionalidades
- `fix/descricao-do-bug` - correções
- `docs/atualizacao-documentacao` - documentação
- `refactor/melhoria-codigo` - refatoração

### 4. Faça as Alterações

Siga os [Padrões de Código](#padr%C3%B5es-de-c%C3%B3digo) ao fazer mudanças.

### 5. Teste suas Alterações

```bash
# Rode os testes (se existirem)
pytest

# Teste manualmente com um script
python3 seu_script_de_teste.py
```

### 6. Commit

```bash
# Adicione mudanças
git add .

# Commit com mensagem descritiva
git commit -m "Add feature: descrição da feature"
```

Formato de mensagem de commit:

```
<type>: <assunto>

<corpo>

<rodape>
```

Tipos comuns:
- `feat`: nova feature
- `fix`: correção de bug
- `docs`: documentação
- `style`: formatação
- `refactor`: refatoração
- `test`: testes
- `chore`: manutenção

### 7. Push e Pull Request

```bash
# Envie para seu fork
git push origin feature/nome-da-feature
```

Depois, abra um Pull Request no GitHub.

## Padrões de Código

### Guia de Estilo Python

Siga **PEP 8** com as seguintes especificações:

#### Formatação

```python
# Comprimento máximo de linha: 100 caracteres
# Identação: 4 espaços (sem tabs)
# Linhas em branco: 2 antes de classes/funções

class MyClass:
    """Docstring da classe."""
    
    def __init__(self):
        """Construtor."""
        self.value = 0
    
    def my_method(self, param: str) -> bool:
        """
        Docstring do método.
        
        Args:
            param: descrição do parâmetro
        
        Returns:
            True se bem-sucedido
        """
        return True
```

#### Convenções de Nomes

```python
# Classes: PascalCase
class DroneController:
    pass

# Funções/métodos: snake_case
def navigate_to_position():
    pass

# Constantes: UPPER_CASE
MAX_ALTITUDE = 100

# Métodos privados: _leading_underscore
def _internal_method():
    pass
```

#### Anotações de Tipo

Use type hints nas assinaturas:

```python
from typing import List, Optional, Union

def navigate(x: float, y: float, z: float, 
             frame_id: str = 'body') -> None:
    """Navega para a posição."""
    pass

def get_waypoints() -> List[Waypoint]:
    """Retorna lista de waypoints."""
    return []
```

#### Docstrings

Use docstrings estilo Google:

```python
def complex_function(param1: int, param2: str, 
                     param3: Optional[float] = None) -> dict:
    """
    Breve descrição da função.
    
    Descrição mais detalhada se necessário.
    
    Args:
        param1: Descrição
        param2: Descrição
        param3: Opcional (default: None)
    
    Returns:
        Dicionário com resultados
    
    Raises:
        ValueError: se param1 for negativo
        IOError: se falhar a operação
    """
    if param1 < 0:
        raise ValueError("param1 must be positive")
    
    return {'key1': 'value', 'key2': param2}
```

### Ferramentas de Qualidade

```bash
# Formate com black
black src/colibricf/

# Verifique estilo com flake8
flake8 src/colibricf/

# Type check com mypy (opcional)
mypy src/colibricf/
```

### Diretrizes ROS

```python
# Importe rospy no nível do módulo
import rospy

# Inicialize o node em __init__ ou main
def __init__(self):
    rospy.init_node('node_name')

# Use rospy.loginfo em vez de print
rospy.loginfo("Informação")
rospy.logwarn("Aviso")
rospy.logerr("Erro")

# Trate shutdown do ROS corretamente
while not rospy.is_shutdown():
    # Fazer trabalho
    rospy.sleep(0.1)
```

## Processo de Pull Request

### Antes de Submeter

- [ ] Código segue os padrões
- [ ] Comentários em trechos complexos
- [ ] Docstrings atualizadas
- [ ] Testes adicionados/atualizados
- [ ] Documentação atualizada
- [ ] Sem breaking changes (ou documentados)
- [ ] Commits limpos e significativos

### Template de PR

```markdown
## Descrição
Breve descrição das mudanças

## Tipo de Mudança
- [ ] Correção de bug
- [ ] Nova feature
- [ ] Breaking change
- [ ] Atualização de docs

## Testes
Como foi testado?
- [ ] Testado em hardware
- [ ] Testado em simulação
- [ ] Testes unitários adicionados

## Checklist
- [ ] Código segue padrões
- [ ] Revisão própria concluída
- [ ] Comentários adicionados
- [ ] Documentação atualizada
- [ ] Sem novos warnings
- [ ] Testes passam

## Issues Relacionadas
Fecha # (número da issue)
```

### Revisão

1. Checks automáticos rodando no PR
2. Revisão por mantenedor
3. Discussão se necessário
4. Aprovação e merge

## Testes

### Testes Manuais

Sempre teste em hardware real ou em simulação:

```python
# Script de exemplo
from colibricf.drone import Drone
import rospy

drone = Drone()

# Teste sua mudança
drone.your_new_feature()

# Verifique comportamento
telem = drone.get_telemetry()
print(f"Result: {telem}")
```

### Testes Unitários (Futuro)

Exemplo de teste:

```python
# tests/test_drone.py
import pytest
from colibricf.drone import Drone

def test_waypoint_creation():
    """Testa a classe Waypoint."""
    from colibricf.drone import Waypoint
    
    wp = Waypoint(1.0, 2.0, 3.0)
    assert wp.x == 1.0
    assert wp.y == 2.0
    assert wp.z == 3.0

def test_distance_calculation():
    """Testa o cálculo de distância."""
    drone = Drone()
    
    distance = drone.get_distance(0, 0, 0, 3, 4, 0)
    assert distance == 5.0
```

Rode:
```bash
pytest tests/
```

## Documentação

### Documentação de Código

- Adicione docstrings a todas as funções e classes públicas
- Inclua exemplos nas docstrings
- Explique algoritmos complexos
- Documente parâmetros e retornos

### Wiki

Ao adicionar features, atualize a wiki:

1. **API Reference**: adicione assinaturas de métodos
2. **Module Guide**: adicione exemplos de uso
3. **Examples**: adicione exemplos práticos
4. **Troubleshooting**: adicione problemas comuns

### Exemplo de Documentação

```python
def new_feature(param: str, value: int = 10) -> bool:
    """
    Breve descrição da nova feature.
    
    Esta feature faz X, Y e Z. É útil quando se deseja
    realizar ABC.
    
    Args:
        param: Descrição do parâmetro
        value: Valor opcional (default: 10)
    
    Returns:
        True se operação suceder
    
    Raises:
        ValueError: se param estiver vazio
    
    Example:
        >>> drone.new_feature("test")
        True
    """
    if not param:
        raise ValueError("param cannot be empty")
    
    # Implementação
    return True
```

## Dúvidas?

- **GitHub Discussions**: para perguntas gerais
- **Issues**: para bugs e requests
- **Email**: educadrones.contato@gmail.com

## Licença

Ao contribuir, você concorda que suas contribuições serão licenciadas sob a MIT License.

---

**Obrigado por contribuir com o Colibri Code Functions!** 🚁

Suas contribuições ajudam a tornar a programação de drones mais acessível.

[← Voltar para Home](../Home)

```
