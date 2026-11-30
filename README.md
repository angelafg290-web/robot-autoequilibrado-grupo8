# robot-autoequilibrado-grupo8
Robot autoequilibrado tipo Minion – ME4250 Grupo 8


<p>
  <img height="350" alt="Modelo CAD del Minion" src="https://github.com/user-attachments/assets/49957a82-0380-4e9e-87e3-fc4efe9bca54" />
  <img height="350" alt="Prototipo final del Minion" src="https://github.com/user-attachments/assets/7cbc4766-3698-4743-8e8e-fb2a8559884d" />
</p>




## Integrantes 
- Macarena Quintana F.
- Angela Fernández G.
- Adriano Villaroel
- Sebastián Reyes

## Profesor
- Harold Valenzuela
## Auxiliar
- Emilia Gutiérrez
## Ayudantes
- Fernanda Echeverría
- Joaquín Zúñiga
# Índice de contenidos

## Descripción

Este repositorio reúne la documentación, el código y los modelos CAD del robot autobalancín Minion, desarrollado para el curso ME4250 Mecatrónica.

El Minion es un robot de dos ruedas que funciona como un péndulo invertido y está diseñado para mantener el equilibrio de forma autónoma. Su carcasa está inspirada en el personaje Minion y responde a la temática «películas» del curso. La estructura interna se organiza en tres niveles, con la batería fijada bajo la placa inferior. La cabeza se monta a presión y se retira tirando hacia arriba para acceder al interior.

El Arduino Uno estima la inclinación del robot mediante un filtro complementario que combina las mediciones del acelerómetro y del giroscopio del MPU-6050. El controlador PID compara esa estimación con el ángulo de referencia y envía una orden al puente H L298N, que acciona los motores. Cuando el cuerpo se inclina, las ruedas desplazan la base en el sentido de la caída para recuperar la vertical.

**Características principales**

- **Modelado CAD:** Diseño de la carcasa y de la estructura interna en Fusion 360.
- **Fabricación:** Tres placas de acrílico de 3 mm cortadas con láser y unidas por columnas de PLA. Carcasa impresa en 3D en PLA, pintada y decorada con goma EVA.
- **Electrónica:** Arduino Uno, módulo inercial MPU-6050, puente H L298N, dos motores de corriente continua y una batería de dos pilas.
- **Control:** PID implementado en C++, con modos de sensor, motores y balanceo.

# Objetivos
El objetivo principal de este proyecto es el diseño mecatrónico y la construcción de un robot autobalancín funcional inspirado en un Minion. Lo central del desafío consiste en implementar un controlador PID capaz de mantener el equilibrio dinámico del sistema, compensando la inercia generada por la masa superior de su estructura.

Para lograr este objetivo, se integrarán componentes electrónicos esenciales utilizando un microcontrolador Arduino UNO como unidad central de procesamiento. Este gestionará la lógica de control programada en C++ y la lectura continua de datos del sensor inercial MPU-6050 (encargado de medir los ángulos de inclinación) para comandar los actuadores (motores DC acoplados a las ruedas). Además, el proyecto incluye el diseño de una estética original y atractiva, estructurando el modelo CAD en niveles internos para lograr la geometría fluida del personaje sin comprometer la viabilidad mecánica del péndulo invertido.

Es importante definir que el alcance del proyecto se centra en la integración exitosa del hardware y en la demostración de un sistema de autobalanceo. Por lo tanto, aunque el prototipo físico deba lidiar con las complejidades de un centro de masa elevado debido a su diseño asimétrico, el objetivo principal radica en la aplicación práctica de la teoría de control para superar este reto.

# Listado de materiales
## Hardware
### Estructura
### Componentes electrónicos

# Diseño
## Inspiración
## Iteraciones
# Electrónica
El hardware de este robot autobalancín está compuesto por un microcontrolador central que procesa la información sensorial y comanda los actuadores en cuestión de milisegundos. La arquitectura electrónica se divide en los siguientes componentes principales:

- Microcontrolador (Arduino): Ejecuta el lazo de control PID a alta velocidad y coordina la comunicación continua entre los sensores y el actuador.
- Módulo MPU6050 (Giroscopio y Acelerómetro): Es el encargado de medir la inclinación física del cuerpo completo del robot en el espacio. Es el sensor principal que proporciona la retroalimentación del ángulo real.
- Driver de Motores L298N: Actúa como puente de potencia; recibe las señales lógicas de dirección y los pulsos de velocidad (PWM) desde el microcontrolador, y las transforma en la corriente eléctrica necesaria para mover ambos motores.
- Motores DC: Proporcionan el torque necesario para desplazar la base de la estructura e intentar devolver el centro de masa a su punto de equilibrio vertical.
  
Distribución de Energía Debido a la alta demanda de corriente que exigen los motores al cambiar de dirección abruptamente para equilibrar la estructura, el circuito requiere una fuente de alimentación externa con buena capacidad de descarga, conectada directamente al módulo L298N.

# Software y lógica

El bloque de texto que contiene el código con el que se programó el PID se puede encontrar en su respectiva carpeta.

El propósito de este proyecto es lograr que el robot mantenga el equilibrio en dos ruedas de forma autónoma, pero debido a naturaleza inestable tenderá a caer hacia adelante o hacia atrás. Para contrarrestar la gravedad se utiliza un sistema de control de lazo cerrado que calcula constantemente su ángulo de inclinación y acelera sus ruedas en la misma dirección de la caída, empujando la base debajo del centro de masa para regresar a su punto de equilibrio (0 grados). La siguiente imagen corresponde al diagrama del sistema de control que muestra el flujo de las señales, más adelante se explica con mayor detalle la descripción de cada parte.

(Insert image control cerrado)

El código está diseñado para operar en un ciclo de tiempo determinado (200 Hz o cada 5 milisegundos) y se divide en tres pilares fundamentales:

1. Calibración y lectura sensorial Al encender, el sistema ejecuta una fase de calibración de 3 segundos. Durante este tiempo, promedia los valores en reposo del sensor MPU6050 para establecer un "cero" real, compensando cualquier error de fábrica. Durante el ciclo continuo, el sistema calcula el ángulo de inclinación actual (input_angle), fusionando los datos del acelerómetro y el giroscopio mediante un filtro complementario. Este filtro se configura para un 98% en las lecturas del giroscopio y en un 2% en el acelerómetro, para corregir el error acumulado que sufre el giroscopio a largo plazo.

2. Controlador PID El error entre el ángulo objetivo y el real alimenta la ecuación de control PID, que calcula la fuerza necesaria (output_u) para enderezar el robot:

- Proporcional (Kp): La fuerza principal; cuanto más se inclina el robot, más potencia exige.
- Integral (Ki): Acumula errores pasados para corregir pequeñas desviaciones. Incluye un límite (anti-windup) para evitar que la memoria se sature si el sistema no logra estabilizarse inmediatamente.
- Derivador (Kd): Reacciona a la velocidad de la caída; frena la potencia si el robot ya está regresando rápidamente a su centro, evitando que oscile de un lado a otro.

3. Accionamiento de Motores y Seguridad El código compensa la fricción sumando un pulso mínimo (MIN_PWM = 30), asegurando que los motores reaccionen instantáneamente ante cualquier corrección, por muy pequeña que sea. Adicionalmente, se incluye un mecanismo de seguridad pasivo: si el ángulo supera los 60 grados de inclinación (ANGULO_CORTE), el sistema asume que la estructura ya cayó. Para evitar daños o movimientos erráticos por el suelo se corta la potencia y se reinicia la memoria del controlador.
