```markdown
# Exemplos e Tutoriais

Exemplos práticos e tutoriais passo a passo para aplicações comuns com drones Colibri.

## Sumário

- [Missões Básicas](#missões-básicas)
- [Fotografia e Mapeamento](#fotografia-e-mapeamento)
- [Sistemas de Entrega](#sistemas-de-entrega)
- [Inspeção e Monitoramento](#inspeção-e-monitoramento)
- [Busca e Resgate](#busca-e-resgate)
- [Missões Avançadas](#missões-avançadas)

## Missões Básicas

### Decolar e Pousar (simples)

```python
#!/usr/bin/env python3
from colibricf.drone import Drone
import rospy

# Inicialização do drone
drone = Drone()

# Armar motores
drone.arm()
rospy.sleep(3)

# Decolar para 1.5 metros
drone.navigate_wait(z=1.5, auto_arm=True)

# Pairar por 5 segundos
rospy.sleep(5)

# Pousar
drone.land_wait()
```

### Padrão em Quadrado

```python
from colibricf.drone import Drone, Waypoint
import rospy

drone = Drone()

# Definir waypoints de um quadrado (3x3 m)
waypoints = [
	Waypoint(0, 0, 1.5),
	Waypoint(3, 0, 1.5),
	Waypoint(3, 3, 1.5),
	Waypoint(0, 3, 1.5),
	Waypoint(0, 0, 1.5),
]

# Executar missão
drone.arm()
rospy.sleep(3)
drone.navigate_wait(z=1.5, auto_arm=True)

drone.waypoint_navigate(waypoints)

drone.land_wait()
```

### Padrão 8

```python
from colibricf.drone import Drone
import rospy
import math

drone = Drone()

drone.arm()
rospy.sleep(3)
drone.navigate_wait(z=2.0, auto_arm=True)

# Padrão 8
radius = 2.0
for t in range(0, 360, 10):
	rad = math.radians(t)
	x = radius * math.sin(rad)
	y = radius * math.sin(2 * rad) / 2
	drone.navigate_wait(x=x, y=y, z=2.0, speed=0.8)

drone.navigate_wait(x=0, y=0, z=2.0)
drone.land_wait()
```

## Fotografia e Mapeamento

### Grade de Fotografia Aérea

```python
from colibricf.task import Task
import cv2
import rospy

class SurveyGrid(Task):
	"""Captura fotos em padrão de grade"""
    
	def __init__(self, rows=4, cols=4, spacing=5.0, altitude=10.0):
		super().__init__()
		self.rows = rows
		self.cols = cols
		self.spacing = spacing
		self.altitude = altitude
    
	def mission(self):
		print(f"Starting {self.rows}x{self.cols} survey grid")
        
		# Decolar
		self.drone.arm()
		rospy.sleep(3)
		self.drone.navigate_wait(z=self.altitude, auto_arm=True)
        
		photo_count = 0
        
		for i in range(self.rows):
			for j in range(self.cols):
				x = i * self.spacing
				y = j * self.spacing
                
				print(f"Grid point ({i}, {j})")
				self.drone.navigate_wait(x=x, y=y, z=self.altitude)
				rospy.sleep(1)
                
				# Capturar foto
				frame = self.camera.retrieve_cv_frame()
				filename = f'/home/pi/survey/grid_{i}_{j}.jpg'
				cv2.imwrite(filename, frame)
				photo_count += 1
        
		print(f"Survey complete! Captured {photo_count} photos")
        
		# Voltar para casa
		self.drone.navigate_wait(x=0, y=0, z=self.altitude)

# Executar grid 5x5 a 15m
task = SurveyGrid(rows=5, cols=5, spacing=10.0, altitude=15.0)
task.run()
```

### Panorama

```python
from colibricf.task import Task
import cv2
import rospy
import math

class Panorama(Task):
	"""Captura fotos panorâmicas 360°"""
    
	def __init__(self, altitude=5.0, num_photos=8):
		super().__init__(gpio=14)  # Gimbal servo
		self.altitude = altitude
		self.num_photos = num_photos
    
	def mission(self):
		print("Starting panoramic capture")
        
		# Decolar
		self.drone.arm()
		rospy.sleep(3)
		self.drone.navigate_wait(z=self.altitude, auto_arm=True)
        
		# Centralizar gimbal
		self.servo.pwm_neutral()
		rospy.sleep(1)
        
		# Capturar fotos em círculo
		angle_step = 2 * math.pi / self.num_photos
        
		for i in range(self.num_photos):
			angle = i * angle_step
			yaw = angle
            
			print(f"Photo {i+1}/{self.num_photos} at {math.degrees(angle):.1f}°")
            
			# Rotacionar para o ângulo
			self.drone.set_yaw(yaw=yaw)
			rospy.sleep(2)
            
			# Capturar
			frame = self.camera.retrieve_cv_frame()
			cv2.imwrite(f'/home/pi/panorama/pano_{i:02d}.jpg', frame)
        
		print("Panorama complete!")

task = Panorama(altitude=8.0, num_photos=12)
task.run()
```

## Sistemas de Entrega

### Entrega de Pacote

```python
from colibricf.task import Task
import rospy

class PackageDelivery(Task):
	"""Missão autônoma de entrega de pacote"""
    
	def __init__(self, delivery_point, package_weight=0.5):
		super().__init__(gpio=17)  # Servo de liberação
		self.delivery_point = delivery_point
		self.package_weight = package_weight
		self.FLIGHT_ALT = 15.0
		self.DROP_ALT = 3.0
    
	def mission(self):
		print("=== PACKAGE DELIVERY MISSION ===")
        
		# Pré-voo
		self.preflight_check()
        
		# Segurar pacote
		print("[1/6] Securing package...")
		self.servo.pwm_low(sleep=1.0)
        
		# Decolar
		print("[2/6] Taking off...")
		self.drone.arm()
		rospy.sleep(3)
		self.drone.navigate_wait(z=self.FLIGHT_ALT, auto_arm=True)
        
		# Navegar até ponto de entrega
		print(f"[3/6] Flying to delivery point...")
		self.drone.navigate_wait(
			x=self.delivery_point[0],
			y=self.delivery_point[1],
			z=self.FLIGHT_ALT
		)
        
		# Descer para entrega
		print("[4/6] Descending for delivery...")
		self.drone.navigate_wait(
			x=self.delivery_point[0],
			y=self.delivery_point[1],
			z=self.DROP_ALT
		)
		rospy.sleep(2)
        
		# Liberar pacote
		print("[5/6] Releasing package...")
		self.servo.pwm_high(sleep=2.0)
		print("Package delivered!")
        
		# Voltar servo ao neutro
		self.servo.pwm_neutral()
        
		# Voltar para casa
		print("[6/6] Returning to launch...")
		self.drone.navigate_wait(x=0, y=0, z=self.FLIGHT_ALT)
        
		print("Mission complete!")
    
	def preflight_check(self):
		telem = self.drone.get_telemetry()
		if telem.battery_voltage < 11.0:
			raise Exception(f"Battery too low: {telem.battery_voltage:.1f}V")
		print(f"Preflight OK - Battery: {telem.battery_voltage:.1f}V")

# Executar entrega
delivery_location = (50, 30)  # 50m x, 30m y
task = PackageDelivery(delivery_location, package_weight=0.8)
task.run()
```

## Inspeção e Monitoramento

### Inspeção de Estruturas

```python
from colibricf.task import Task
import cv2
import rospy
import math

class StructureInspection(Task):
	"""Inspeciona estrutura orbitando ao redor dela"""
    
	def __init__(self, structure_location, radius=5.0, altitude=10.0):
		super().__init__(gpio=14)  # Gimbal
		self.structure = structure_location
		self.radius = radius
		self.altitude = altitude
    
	def mission(self):
		print("Starting structure inspection")
        
		# Navegar até a estrutura
		self.drone.arm()
		rospy.sleep(3)
		self.drone.navigate_wait(
			x=self.structure[0],
			y=self.structure[1],
			z=self.altitude,
			auto_arm=True
		)
        
		# Apontar câmera
		self.servo.pwm_low(sleep=1.0)
        
		# Orbit inspection - capturar a cada 30°
		num_photos = 12
		angle_step = 2 * math.pi / num_photos
        
		for i in range(num_photos):
			angle = i * angle_step
            
			# Calcular posição no círculo
			x = self.structure[0] + self.radius * math.cos(angle)
			y = self.structure[1] + self.radius * math.sin(angle)
            
			# Mover para posição
			self.drone.navigate_wait(x=x, y=y, z=self.altitude)
            
			# Calcular yaw apontando para o centro
			yaw_to_center = math.atan2(
				self.structure[1] - y,
				self.structure[0] - x
			)
			self.drone.set_yaw(yaw=yaw_to_center)
			rospy.sleep(1)
            
			# Capturar foto
			frame = self.camera.retrieve_cv_frame()
			cv2.imwrite(f'/home/pi/inspection/angle_{i:02d}.jpg', frame)
			print(f"Photo {i+1}/{num_photos} at {math.degrees(angle):.1f}°")
        
		# Retornar gimbal ao neutro
		self.servo.pwm_neutral()
        
		print("Inspection complete!")

# Inspecionar estrutura em (25,25)
task = StructureInspection(
	structure_location=(25, 25),
	radius=8.0,
	altitude=12.0
)
task.run()
```

## Busca e Resgate

### Padrão de Busca (lawnmower)

```python
from colibricf.task import Task
import cv2
import rospy

class AreaSearch(Task):
	"""Busca em área usando padrão de 'lawnmower'"""
    
	def __init__(self, area_size=50, lane_spacing=10.0, altitude=15.0):
		super().__init__()
		self.area_size = area_size
		self.lane_spacing = lane_spacing
		self.altitude = altitude
    
	def mission(self):
		from colibricf.cv.face_detect import detectFace
        
		print("Starting area search mission")
        
		self.drone.arm()
		rospy.sleep(3)
		self.drone.navigate_wait(z=self.altitude, auto_arm=True)
        
		detections = []
		num_lanes = int(self.area_size / self.lane_spacing)
        
		for lane in range(num_lanes):
			y = lane * self.lane_spacing
            
			if lane % 2 == 0:
				for x in range(0, self.area_size, 5):
					self.search_point(x, y, detections)
			else:
				for x in range(self.area_size, 0, -5):
					self.search_point(x, y, detections)
        
		print(f"\nSearch complete! Found {len(detections)} potential targets")
        
		# Voltar para inicio
		self.drone.navigate_wait(x=0, y=0, z=self.altitude)
    
	def search_point(self, x, y, detections):
		from colibricf.cv.face_detect import detectFace
        
		self.drone.navigate_wait(x=x, y=y, z=self.altitude)
        
		frame = self.camera.retrieve_cv_frame()
		gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
		faces = detectFace(gray)
        
		if len(faces) > 0:
			print(f"FOUND: {len(faces)} person(s) at ({x}, {y})")
			detections.append((x, y, len(faces)))
			cv2.imwrite(f'/home/pi/search/found_{x}_{y}.jpg', frame)

task = AreaSearch(area_size=100, lane_spacing=15.0, altitude=20.0)
task.run()
```

## Missões Avançadas

### Corrida por Waypoints

```python
from colibricf.drone import Drone, Waypoint
import rospy
import time

drone = Drone()

# Waypoints da pista
course = [
	Waypoint(0, 0, 2),
	Waypoint(10, 0, 2),
	Waypoint(10, 10, 4),
	Waypoint(20, 10, 4),
	Waypoint(20, 0, 2),
	Waypoint(30, 0, 6),
	Waypoint(30, 10, 6),
	Waypoint(0, 10, 2),
	Waypoint(0, 0, 2),
]

print("=== RACE COURSE ===")
print(f"Waypoints: {len(course)}")

# Iniciar
drone.arm()
rospy.sleep(3)

start_time = time.time()

# Correr pelo percurso em máxima velocidade
drone.navigate_wait(z=2.0, auto_arm=True)

for i, wp in enumerate(course):
	print(f"Waypoint {i+1}/{len(course)}")
	drone.navigate_wait(x=wp.x, y=wp.y, z=wp.z, speed=2.0)

elapsed = time.time() - start_time

# Finalizar
drone.land_wait()

print(f"\nRace complete!")
print(f"Time: {elapsed:.1f} seconds")
```

### Follow-Me Autônomo

```python
from colibricf.task import Task
import rospy

class FollowMe(Task):
	"""Seguir pessoa autonomamente"""
    
	FOLLOW_ALTITUDE = 2.5
	FOLLOW_DISTANCE = 3.0  # metros atrás da pessoa
    
	def mission(self):
		print("Starting Follow-Me mode")
		print("Stand in front of drone to start following")
        
		# Armar e decolar
		self.drone.arm()
		rospy.sleep(3)
		self.drone.navigate_wait(z=self.FOLLOW_ALTITUDE, auto_arm=True)
        
		# Iniciar seguimento
		print("Following enabled - move around!")
		self.drone.follow()

task = FollowMe()
task.run()
```

---

## Ver Também

- [Módulo Drone](Drone-Module) - Referência de controle de voo
- [Módulo Câmera](Camera-Module) - Referência de captura de imagem
- [Task Framework](Task-Framework) - Estrutura de missões
- [Visão Computacional](Computer-Vision) - Capacidades de CV

[← Voltar para Home](Home) | [Próximo: API Reference →](API-Reference)

```
# Exemplos e Tutoriais (pt-BR)

Coleção de exemplos práticos e tutoriais passo a passo para aplicações comuns com drones Colibri.

> Tradução inicial automática — revisar conteúdo técnico e exemplos de código.

Veja também: [Examples and Tutorials (EN)](../Examples-and-Tutorials)
