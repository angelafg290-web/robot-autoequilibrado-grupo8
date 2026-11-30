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


# Listado de materiales

## Hardware

### Estructura

| Componente | Cant. | Material | Proceso | Archivo asociado |
| :--- | :---: | :--- | :--- | :--- |
| Carcasa del Minion | 3 | PLA | Impresión 3D | Carcasa superior, media e inferior |
| Placas estructurales | 3 | Acrílico de 3 mm | Corte láser | Placa inferior, placa media y placa superior |
| Barras estructurales de 50 mm | 8 | PLA | Impresión 3D | Barra de 50 mm |
| Soportes de motor y del sensor | 2 | PLA | Impresión 3D | Soporte de motor y  del sensor |
| Ruedas | 2 | — | Componente comercial | — |
| Pernos M3x12 | 32 | — | Componente comercial | — |
| Pernos M3x30 | 4 | — | Componente comercial | — |
| Tuercas M3 | 30 | — | Componente comercial | — |
| Pintura y goma EVA | — | — | Acabado de la carcasa | — |

### Componentes electrónicos

| Componente | Cant. | Uso |
| :--- | :---: | :--- |
| Arduino Uno | 1 | Ejecutar el programa de control |
| Sensor MPU-6050 | 1 | Medir la aceleración y la velocidad angular para estimar la inclinación |
| Driver H L298N | 1 | Controlar el giro y la velocidad de ambos motores |
| Motor 6V | 2 | Accionar las ruedas |
| Batería 3,7 V | 2 | Alimentar el circuito de potencia |
| Portabaterías | 1 | Sujetar y conectar las dos pilas |
| Interruptor | 1 | Conectar y cortar la alimentación del puente H |
| Cables de conexión | 1 conjunto | Interconectar los componentes electrónicos |
