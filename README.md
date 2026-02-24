# Instituto Tecnológico de Pachuca 
## Ingeniería en tecnologías de la Información y Comunicaciones
### Interacción Humano - Computadora

#### Aplicación web de reconocimiento de gestos en tiempo real para control inteligente mediante visión por computadora.

#### Este proyecto es un sistema web de control inteligente por gestos que utiliza visión por computadora para detectar movimientos de la mano en tiempo real a través de la cámara del dispositivo.

#### La aplicación está desarrollada con JavaScript y emplea la librería MediaPipe Tasks Vision para el reconocimiento de gestos, permitiendo interpretar distintas posiciones de la mano y traducirlas en comandos específicos de navegación.

#### El sistema identifica gestos como:

#### Mano abierta → Avanzar

#### Puño cerrado → Detener

#### Índice levantado (según mano) → Vuelta izquierda / derecha

#### Señal de paz → Giro de 90°

#### Pulgar arriba / abajo → Giro de 360°

#### El reconocimiento se realiza en tiempo real mediante el modelo gesture_recognizer de Google, procesando los fotogramas del video y detectando tanto el tipo de gesto como la mano utilizada (izquierda o derecha).

Profesor: **Víctor Manuel Pinedo Fernández**

Práctica: **1.4 Reconocimiento de gestos**

Autor: **Alicia Yamileth Mariano Reséndiz**

Fecha: **23/02/2026**
