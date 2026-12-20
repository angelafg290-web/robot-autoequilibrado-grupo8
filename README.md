# Robot autoequilibrado Minion

ME4250 Mecatrónica · Grupo 8 · Universidad de Chile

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


## Estructura del repositorio

| Directorio | Contenido |
| --- | --- |
| [CAD](./CAD/) | Modelos y archivos utilizados para diseñar y fabricar las piezas del Minion. |
| [Materiales](./Materiales/) | Listado de piezas, materiales de fabricación y componentes electrónicos. |
| [Código](./Codigo/) | Programa de Arduino en C++ con los modos de sensor, motores y balanceo. |
| [Diagramas](./Diagramas/) | Esquema de conexiones eléctricas y diagrama de bloques del control automático. |
| [Multimedia](./Multimedia/) | Fotos y videos de los avances y del funcionamiento del prototipo. |






## Descripción del proyecto

El Minion es un robot autoequilibrado de dos ruedas que funciona como un péndulo invertido. Su carcasa está inspirada en el personaje Minion y responde a la temática «películas» del curso. El conjunto se diseñó en Fusion 360 y se fabricó con tres placas de acrílico cortadas con láser, columnas de PLA y una carcasa impresa en 3D. La cabeza se monta a presión y se puede retirar para acceder a los componentes internos.

Un Arduino Uno estima la inclinación del cuerpo mediante un filtro complementario que combina las mediciones del acelerómetro y del giroscopio del MPU-6050. El controlador PID utiliza esa estimación y el ángulo de referencia para calcular la orden que recibe el driver H L298N. Cuando el robot se inclina, los motores desplazan las ruedas en el sentido de la caída para corregir la inclinación.

**Características principales**

- **Modelado CAD:** Diseño de la carcasa y de la estructura interna en Fusion 360.
- **Fabricación:** Tres placas de acrílico de 3 mm cortadas con láser y unidas por columnas de PLA. Carcasa impresa en 3D en PLA, pintada y decorada con goma EVA.
- **Electrónica:** Arduino Uno, módulo inercial MPU-6050, puente H L298N, dos motores de corriente continua y una batería de dos pilas.
- **Control:** PID implementado en C++, con modos de sensor, motores y balanceo.

## Diagramas

### Diagrama esquemático electrónico

<p align="center">
  <img width="90%" alt="Esquemático electrónico" src="https://github.com/user-attachments/assets/32dd813a-caee-4573-9427-151c25192d74" />
</p>

### Diagrama de control automático

<p align="center">
  <img width="90%" alt="Control automático" src="https://github.com/user-attachments/assets/57893be5-879b-490b-b999-6426128c7f97" />
</p>
