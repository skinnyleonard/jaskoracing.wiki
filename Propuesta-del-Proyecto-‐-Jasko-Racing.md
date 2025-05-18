# Propuesta de tema - Laboratorio y Programación 6to año

## Tema: Videojuego de Carreras 2D “Jasko Racing”

**Fecha:** 21/04/2025

### Integrantes del grupo de trabajo
- Leonel Ivan Cuello  
- Lautaro Griggio  
- Jesús Damián Fernández Martínez  

---

## Índice

1. Introducción  
   1.1 Objetivo  
2. Alcance  
   2.1 Bibliotecas y motor de juego  
   2.2 Herramientas de desarrollo  
   2.3 Assets del proyecto  
   2.4 Música y efectos de sonido  
   2.5 Gestión del proyecto  
3. Descripción de la propuesta  
   3.1 Concepto y trama del juego  
   3.2 Vista y aspecto gráfico  
   3.3 Controles del Juego  
   3.4 Mecánicas  
   3.5 Diseño de mapas  
   3.6 Elementos del juego  
4. Aportes  
5. Aprobación  

---

## 1. Introducción

### 1.1 Objetivo

El objetivo es realizar un juego de carreras con varios “estilos de carrera”: rally, F1 y estándar. Nos basamos en juegos como Dirt 3, Formula 1 98 y Gran Turismo. Gráficamente, tomamos como referencia Mario Kart Super Circuit y F-Zero (modo gráfico “Modo-7”). También se implementará un sistema de Turbo.

El juego será estilo arcade: todo desbloqueado desde el inicio. El propósito es aprobar la materia, mejorar como programadores y crear un proyecto jugable.

---

## 2. Alcance

### Alcance deseable

- Multijugador online hasta 8 personas  
- Varios mapas para cada estilo de carrera  
- Modo historia  
- Modo competición estilo Mario Kart  
- 8 autos por estilo  
- Vida del vehículo en choques  
- Estadísticas distintas para vehículos

### Alcance mínimo

- Modo time trial  
- Multijugador online con 1 jugador más  
- Mínimo 1 estilo de carrera  
- 4 autos  
- Implementación de vida del vehículo

---

## 3. Temas a investigar

### 3.1 Bibliotecas y motor de juego

- LibGDX  
- Box2D (física)  
- Scene2D

### 3.2 Herramientas de desarrollo

- Paint.net o Pixel Art para gráficos  
- Tiled para mapas

### 3.3 Assets del proyecto

- Ideal: 100% propios  
- Modelos 3D de Sketchfab y similares  
- Mapas creados por el equipo

### 3.4 Música y efectos de sonido

- Música y efectos de sitios como YouTube  
- Adaptados a la ambientación

### 3.5 Gestión del proyecto

- Repositorio en GitHub  
- Documentación de cambios, assets, música, y links de investigación

---

## 4. Descripción de la propuesta

### 4.1 Concepto y trama del juego

El protagonista es Jasko P. Balini, un piloto VIP invitado a una carrera extrema. Competís en Rally, F1 y Estándar.

### 4.2 Vista y aspecto gráfico

- Vista desde atrás del vehículo  
- Gráficos en pixel art estilo Modo-7  
- Inspiración: F-Zero y Super Mario Kart

### 4.3 Controles del Juego

- **W**: Acelerar  
- **S**: Frenar/Reversa  
- **A/D**: Izquierda/Derecha  
- **R**: Reiniciar auto  
- **Espacio**: Freno de mano  
- **Esc**: Pausa  
- **Enter**: Empezar  
- **Shift**: Usar Turbo  

### 4.4 Mecánicas

- **Multijugador online** hasta 8 jugadores  
- **Estado del vehículo**: barra de salud  
- **Tiempos récord**: comparación con partidas anteriores  
- **Turbo Blocks**: aceleración extra temporal  
- **Checkpoints**: para Rally y seguimiento de posición

#### 4.4.1 Estilos de carrera

##### Estándar
- **Velocidad**: [••••-]  
- **Agarre**: [••••-]  
- **Aceleración**: [•••–]

##### F1
- **Velocidad**: [•••••]  
- **Agarre**: [•••••]  
- **Aceleración**: [•••••]

##### Rally
- **Velocidad**: [•••–]  
- **Agarre**: [••—]  
- **Aceleración**: [••••-]  
- Sin Turbo Blocks por razones de balanceo

---

## 5. Diseño de mapas

### 5.1 Estándar

- Carreras por vueltas (3 a 6)  
- Estilo F1 o Estándar  
- Mapas estilo circuito o ciudad  
- Incluyen Turbo Blocks

### 5.2 Punto A a B

- Para estilo Rally  
- Recorrido único  
- Checkpoints para mostrar tiempos  
- Ambientación: montañas, bosques, etc.  
- Sin Turbo Blocks

---

## 6. Elementos del juego

### 6.1 Autos

Variedad por estilo. No tienen mejoras o estadísticas distintas.

### 6.2 Meta

Inicio y fin de la carrera.

### 6.3 Turbo Blocks

Objetos que otorgan turbo al tocarlos.

### 6.4 Checkpoints

Muestran posiciones y tiempos.

---

### 6.5 HUD (Interfaz)

- Velocímetro  
- Posición  
- Tiempo  
- Comparación de tiempo (Rally)  
- Vuelta actual  
- Salud del auto (0% = descalificado)

---

## 7. Aportes

- Tres estilos de carrera en un solo juego  
- Mapas que no repiten vueltas  
- Sistema de salud del vehículo
