/*
  ============================================================
  Mini Robot Auto-balancín - CODIGO V7
  ME4250 Mecatrónica

  Placa:   Arduino UNO
  Driver:  HW-095 (L298N, puente H doble)
  Sensor:  GY-521 (MPU-6050)

  Conexiones:
    Driver HW-095 -> Arduino : ENA->5  IN1->6  IN2->7  IN3->8  IN4->9  ENB->10  GND->GND
    GY-521        -> Arduino : VCC->5V  GND->GND  SCL->A5  SDA->A4  (XDA, XCL, AD0 e INT libres)
    Batería -> Driver : (+) -> interruptor -> +12V      (-) -> GND
    Motores -> Driver : izquierdo -> OUT1 y OUT2      derecho -> OUT3 y OUT4
    La batería NO entra por el jack del Arduino: va directo al driver.
    Quitar los jumpers de ENA y ENB del HW-095 para poder controlar la velocidad con PWM.
  ============================================================
  Cambios respecto a V6:
    - Se agregó la función diagnosticarI2C() que faltaba (V6 no compilaba porque
      setup() la llamaba pero no estaba definida).
    - Se aclaró cómo fijar ANGULO_EQUILIBRIO con el MODO_SENSOR.
  ============================================================
*/

#include <Wire.h>

// ---------- 1. PINES ----------
// Motor izquierdo
const int IZQ_VEL  = 5;    // ENA: velocidad (PWM)
const int IZQ_DIR1 = 6;    // IN1: dirección
const int IZQ_DIR2 = 7;    // IN2: dirección

// Motor derecho
const int DER_DIR1 = 8;    // IN3: dirección
const int DER_DIR2 = 9;    // IN4: dirección
const int DER_VEL  = 10;   // ENB: velocidad (PWM)

const int LED = 13;        // LED de la placa: calibración y estado


// ---------- 2. MODO DE FUNCIONAMIENTO ----------
const int MODO_SENSOR   = -1;
const int MODO_BALANCEO = 1;
const int MODO_MOTORES  = 2;
const int MODO = MODO_BALANCEO;   // dejar en MODO_SENSOR hasta terminar las pruebas de calibración


// ---------- 3. PARÁMETROS DEL SENSOR ----------
// Orientación del módulo en el robot.
const uint8_t EJE_FRENTE   = 2;   // provisional, lo verificamos abajo
const uint8_t EJE_VERTICAL = 0;   // ahora X es el que apunta hacia arriba
const uint8_t EJE_GIRO     = 1;   // provisional, lo verificamos abajo

const int SIGNO_VERTICAL = -1;     // el eje vertical debe marcar +1
const int SIGNO_FRENTE   = 1;     // inclinar hacia adelante debe dar ángulo positivo
const int SIGNO_GIRO     = 1;     // inclinar hacia adelante debe dar velocidad positiva

const float ALFA = 0.98;                 // peso del giroscopio en el filtro complementario
const unsigned long PERIODO_US = 5000;   // período de muestreo [us] -> 200 Hz
const int   MUESTRAS_CALIB = 500;        // muestras para calibrar el giroscopio (~2 s)
const float MOVIMIENTO_MAX = 3.0;        // [°/s] variación máxima aceptada durante la calibración


// ---------- 4. PARÁMETROS DE CONTROL Y MOTORES ----------
// ANGULO_EQUILIBRIO = ángulo que mide el robot cuando está PERFECTAMENTE equilibrado.
// Para ajustarlo: pon MODO = MODO_SENSOR, sostén el robot en equilibrio y anota el valor
// de "angulo" que aparece en el monitor serie. Ese número va aquí.
const float ANGULO_EQUILIBRIO = -2;

const float KP = 400;    // [PWM/°]        valores INICIALES, se ajustan en el Avance 3
const float KI = 15;     // [PWM/(°·s)]
const float KD = 30;     // [PWM/(°/s)]
const float INTEGRAL_MAX = 400.0;      // [°·s] límite de la integral (anti-windup)

const float ANGULO_ARMADO = 5.0;      // [°] los motores se activan al levantar el robot a ±5° del equilibrio
const float ANGULO_CAIDA  = 25.0;    // [°] sobre esto se considera caído y se apagan los motores.


const int   PWM_MINIMO    = 60;       // PWM con que la rueda recién parte
const float FACTOR_DER    = 1;     // < 1 si el motor derecho gira más rápido que el izquierdo
const int   SIGNO_MOTORES = 1;        // -1 si al inclinar hacia adelante las ruedas giran hacia atrás


// ---------- 5. VARIABLES ----------
uint8_t mpuDir   = 0x68;              // dirección I2C: 0x68 con AD0 libre o a GND, 0x69 con AD0 a 5V (se detecta sola)
uint8_t errorI2C = 0;                 // último código de error de la comunicación con el sensor
float acc[3];                         // aceleración en X, Y, Z [g]
float gir[3];                         // velocidad angular en X, Y, Z [°/s]
float offsetGiro[3] = {0, 0, 0};      // desviación del giroscopio en reposo [°/s]
float angulo   = 0;                   // ángulo filtrado [°]
float integral = 0;                   // integral del error [°·s]
bool  activo   = false;               // true = robot cerca de la vertical, control habilitado
unsigned long tAnterior = 0;
int   contadorImpresion = 0;
unsigned int erroresLectura = 0;


// ---------- 6. FUNCIONES DEL SENSOR ----------

void escribirRegistro(uint8_t reg, uint8_t valor) {
  Wire.beginTransmission(mpuDir);
  Wire.write(reg);
  Wire.write(valor);
  Wire.endTransmission();
}

uint8_t leerRegistro(uint8_t reg) {
  Wire.beginTransmission(mpuDir);
  Wire.write(reg);
  Wire.endTransmission(false);
  Wire.requestFrom(mpuDir, (uint8_t)1);
  return Wire.available() ? Wire.read() : 0;
}

// Busca el MPU-6050 en sus dos direcciones posibles, con varios intentos por si
// el sensor todavía está partiendo, y lo configura. Devuelve false si no responde.

bool iniciarMPU() {
  const uint8_t direcciones[2] = {0x68, 0x69};
  bool encontrado = false;
  delay(100);                                   // el MPU-6050 necesita hasta 100 ms para partir
  for (int intento = 0; intento < 3 && !encontrado; intento++) {
    for (int k = 0; k < 2 && !encontrado; k++) {
      Wire.beginTransmission(direcciones[k]);
      uint8_t e = Wire.endTransmission();
      if (e == 0) {
        mpuDir = direcciones[k];
        encontrado = true;
      } else if (k == 0) {
        errorI2C = e;                           // se guarda el error de la dirección normal (0x68)
      }
    }
    if (!encontrado) delay(100);
  }
  if (!encontrado) return false;

  escribirRegistro(0x6B, 0x01);   // PWR_MGMT_1: sale del modo reposo, usa el reloj del giroscopio
  escribirRegistro(0x1A, 0x03);   // CONFIG: filtro pasa bajos interno ~44 Hz (atenúa vibración de motores)
  escribirRegistro(0x1B, 0x00);   // GYRO_CONFIG: rango ±250 °/s -> 131 cuentas por °/s
  escribirRegistro(0x1C, 0x00);   // ACCEL_CONFIG: rango ±2 g    -> 16384 cuentas por g
  delay(100);
  return true;
}

// Escanea el bus I2C y se queda aquí (sin salir) parpadeando el LED para avisar
// que el sensor no respondió. Lista las direcciones que sí contestan, por si el
// módulo quedó en 0x69 o hay otro problema de cableado. Corrige y presiona RESET.
void diagnosticarI2C() {
  Serial.print(F("  Último código de error I2C en 0x68: "));
  Serial.println(errorI2C);
  Serial.println(F("  Escaneando el bus I2C (revisa VCC, GND, SDA->A4, SCL->A5)..."));
  while (true) {
    int encontrados = 0;
    for (uint8_t dir = 1; dir < 127; dir++) {
      Wire.beginTransmission(dir);
      if (Wire.endTransmission() == 0) {
        Serial.print(F("    Dispositivo detectado en 0x"));
        Serial.println(dir, HEX);
        encontrados++;
      }
    }
    if (encontrados == 0)
      Serial.println(F("    No respondió ningún dispositivo en el bus."));
    // Parpadeo lento = estado de error del sensor
    digitalWrite(LED, HIGH); delay(200);
    digitalWrite(LED, LOW);  delay(1800);
  }
}

// Lee los 14 bytes de datos (acelerómetro, temperatura, giroscopio)
// y los convierte a unidades físicas. Devuelve false si la lectura falla.
bool leerMPU() {
  Wire.beginTransmission(mpuDir);
  Wire.write(0x3B);                                   // primer registro de datos (ACCEL_XOUT_H)
  if (Wire.endTransmission(false) != 0) return false;
  if (Wire.requestFrom(mpuDir, (uint8_t)14) != 14) return false;

  int16_t crudo[7];
  for (int i = 0; i < 7; i++) {
    uint8_t alto = Wire.read();                       // cada dato viene en 2 bytes, primero el alto
    uint8_t bajo = Wire.read();
    crudo[i] = (int16_t)(((uint16_t)alto << 8) | bajo);
  }
  for (int i = 0; i < 3; i++) {
    acc[i] = crudo[i] / 16384.0;                      // crudo[3] es la temperatura (no se usa)
    gir[i] = crudo[i + 4] / 131.0 - offsetGiro[i];
  }
  return true;
}

// Ángulo según la dirección de la gravedad [°]. Positivo = inclinado hacia adelante.
// No tiene deriva, pero es ruidoso y se altera cuando el robot acelera.
float anguloAcelerometro() {
  return atan2(-SIGNO_FRENTE * acc[EJE_FRENTE], SIGNO_VERTICAL * acc[EJE_VERTICAL]) * RAD_TO_DEG;
}


void calibrarSensor() {
  while (true) {
    float sumaGir[3] = {0, 0, 0};
    float sumaAcc[3] = {0, 0, 0};
    float minGiro = 1000, maxGiro = -1000;
    int validas = 0;

    for (int n = 0; n < MUESTRAS_CALIB; n++) {
      if (leerMPU()) {
        for (int i = 0; i < 3; i++) {
          sumaGir[i] += gir[i];
          sumaAcc[i] += acc[i];
        }
        minGiro = min(minGiro, gir[EJE_GIRO]);
        maxGiro = max(maxGiro, gir[EJE_GIRO]);
        validas++;
      }
      delay(3);
    }

    if (validas > MUESTRAS_CALIB / 2 && (maxGiro - minGiro) < MOVIMIENTO_MAX) {
      for (int i = 0; i < 3; i++) offsetGiro[i] = sumaGir[i] / validas;

      Serial.print(F("  Offset giroscopio [°/s]: X="));
      Serial.print(offsetGiro[0], 2); Serial.print(F("  Y="));
      Serial.print(offsetGiro[1], 2); Serial.print(F("  Z="));
      Serial.println(offsetGiro[2], 2);

      Serial.print(F("  Aceleración media [g]:   X="));
      Serial.print(sumaAcc[0] / validas, 2); Serial.print(F("  Y="));
      Serial.print(sumaAcc[1] / validas, 2); Serial.print(F("  Z="));
      Serial.println(sumaAcc[2] / validas, 2);

      Serial.print(F("  Eje vertical: "));
      Serial.print(SIGNO_VERTICAL * sumaAcc[EJE_VERTICAL] / validas, 2);
      Serial.println(F(" g (debe ser cercano a +1)"));

      // Con el robot quieto, el acelerómetro solo mide la gravedad: el total debe ser ~1 g
      float magnitud = sqrt(sq(sumaAcc[0] / validas) + sq(sumaAcc[1] / validas) + sq(sumaAcc[2] / validas));
      Serial.print(F("  Aceleración total: "));
      Serial.print(magnitud, 2);
      if (magnitud > 0.85 && magnitud < 1.15) Serial.println(F(" g (OK)"));
      else Serial.println(F(" g -> ADVERTENCIA: debería ser cercana a 1 g. El sensor entrega datos erróneos."));
      return;
    }
    Serial.println(F("  Se detectó movimiento o fallas de lectura. Deja el robot quieto, repitiendo..."));
  }
}


// ---------- 7. FUNCIONES DE MOVIMIENTO ----------

// Mueve un motor. vel de -255 (atrás, máxima) a 255 (adelante, máxima). 0 = detenido.
void moverMotor(int pinDir1, int pinDir2, int pinVel, int vel) {
  vel = constrain(vel, -255, 255);
  if (vel > 0) {                 // adelante
    digitalWrite(pinDir1, HIGH);
    digitalWrite(pinDir2, LOW);
  } else if (vel < 0) {          // atrás
    digitalWrite(pinDir1, LOW);
    digitalWrite(pinDir2, HIGH);
  } else {                       // detenido
    digitalWrite(pinDir1, LOW);
    digitalWrite(pinDir2, LOW);
  }
  analogWrite(pinVel, abs(vel));
}

// Ambas ruedas a la misma velocidad: para balancearse solo hay que avanzar o retroceder
void moverMotores(int vel) {
  vel = vel * SIGNO_MOTORES;
  moverMotor(IZQ_DIR1, IZQ_DIR2, IZQ_VEL, vel);
  moverMotor(DER_DIR1, DER_DIR2, DER_VEL, (int)(vel * FACTOR_DER));
}

void detener() {
  moverMotores(0);
}

// Convierte la salida del PID a PWM compensando la zona muerta:
// bajo PWM_MINIMO la rueda no alcanza a girar, así que la salida parte desde ahí.
int salidaAPWM(float u) {
  u = constrain(u, -255.0, 255.0);
  if (fabs(u) < 1.0) return 0;
  int magnitud = PWM_MINIMO + (int)(fabs(u) * (255 - PWM_MINIMO) / 255.0);
  return (u > 0) ? magnitud : -magnitud;
}


// Prueba de motores (MODO_MOTORES). Ruedas en el aire.
// 1) Cada motor gira 2 s hacia adelante por separado: sirve para revisar el sentido de giro.
// 2) Ambos motores suben el PWM de 5 en 5: anotar el valor en que cada rueda empieza a girar.
void pruebaMotores() {
  Serial.println(F("Motor IZQUIERDO hacia adelante"));
  moverMotor(IZQ_DIR1, IZQ_DIR2, IZQ_VEL, 200 * SIGNO_MOTORES);
  delay(2000);
  detener();
  delay(1000);

  Serial.println(F("Motor DERECHO hacia adelante"));
  moverMotor(DER_DIR1, DER_DIR2, DER_VEL, 200 * SIGNO_MOTORES);
  delay(2000);
  detener();
  delay(1000);

  Serial.println(F("Rampa de PWM: anota el valor en que parte cada rueda"));
  for (int pwm = 0; pwm <= 255; pwm += 5) {
    Serial.print(F("PWM = "));
    Serial.println(pwm);
    moverMotores(pwm);
    delay(400);
  }
  detener();
  Serial.println(F("Fin de la prueba. Se repite en 3 s..."));
  delay(3000);
}


// ---------- 8. SETUP ----------
void setup() {
  Serial.begin(115200);
  Serial.println();
  Serial.println(F("CODIGO V7 - Robot auto-balancín"));

  // Todos los pines que controlan el driver son salidas
  pinMode(IZQ_DIR1, OUTPUT);
  pinMode(IZQ_DIR2, OUTPUT);
  pinMode(IZQ_VEL,  OUTPUT);
  pinMode(DER_DIR1, OUTPUT);
  pinMode(DER_DIR2, OUTPUT);
  pinMode(DER_VEL,  OUTPUT);
  pinMode(LED, OUTPUT);
  detener();                          // partir con el robot quieto

  // El pin 5 genera PWM a ~980 Hz y el pin 10 a ~490 Hz. Esta línea pasa el Timer1
  // (pines 9 y 10) a modo PWM rápido, así ambos motores reciben PWM a ~980 Hz y responden igual.
  TCCR1B |= _BV(WGM12);

  if (MODO == MODO_MOTORES) {
    Serial.println(F("Modo: PRUEBA DE MOTORES (no usa el sensor). Ruedas en el aire."));
    return;
  }

  Wire.begin();
  Wire.setClock(100000);              // I2C a 100 kHz: más tolerante a cables Dupont largos y al ruido de los motores
  Wire.setWireTimeout(3000, true);    // si el ruido de los motores cuelga el bus I2C, se reinicia solo

  Serial.println(F("Iniciando MPU-6050..."));
  if (!iniciarMPU()) {
    Serial.println(F("ERROR: el MPU-6050 no responde. Revisa VCC, GND, SDA->A4 y SCL->A5."));
    diagnosticarI2C();                // no sale de aquí: corrige la conexión y presiona RESET
  }
  Serial.print(F("  Sensor encontrado en 0x"));
  Serial.println(mpuDir, HEX);
  uint8_t quienSoy = leerRegistro(0x75);      // 0x68 en el original; algunos clones dan otro valor
  Serial.print(F("  WHO_AM_I = 0x"));
  Serial.print(quienSoy, HEX);
  if (quienSoy == 0x68) Serial.println(F(" (MPU-6050 original)"));
  else Serial.println(F(" (probablemente un clon: funciona igual si la aceleración total sale OK)"));

  Serial.println(F("Calibrando: deja el robot QUIETO..."));
  digitalWrite(LED, HIGH);
  calibrarSensor();
  digitalWrite(LED, LOW);

  // El filtro parte desde el ángulo que mide el acelerómetro
  leerMPU();
  angulo = anguloAcelerometro();

  Serial.print(F("Listo. Modo: "));
  if (MODO == MODO_BALANCEO)     Serial.println(F("BALANCEO"));
  else if (MODO == MODO_MOTORES) Serial.println(F("PRUEBA DE MOTORES"));
  else                           Serial.println(F("SENSOR (motores apagados)"));
  tAnterior = micros();
}


// ---------- 9. LOOP ----------
void loop() {
  if (MODO == MODO_MOTORES) {          // en la prueba de motores no se usa el sensor
    pruebaMotores();
    return;
  }

  // 9.1 Esperar el siguiente período de muestreo (dt constante = filtro y PID estables)
  unsigned long ahora = micros();
  if (ahora - tAnterior < PERIODO_US) return;
  float dt = (ahora - tAnterior) / 1000000.0;   // [s]
  tAnterior = ahora;

  // 9.2 Leer el sensor. Si la lectura falla, por seguridad se detienen los motores.
  if (!leerMPU()) {
    detener();
    activo = false;
    if (erroresLectura++ % 200 == 0) Serial.println(F("Error de lectura del MPU-6050"));
    return;
  }

  // 9.3 Filtro complementario: el giroscopio manda en tiempos cortos (responde rápido)
  //     y el acelerómetro corrige la deriva en tiempos largos.
  float angAcc = anguloAcelerometro();
  float vel = SIGNO_GIRO * gir[EJE_GIRO];      // [°/s] positivo = inclinándose hacia adelante
  angulo = ALFA * (angulo + vel * dt) + (1 - ALFA) * angAcc;

  // 9.4 Estado: el control solo actúa con el robot cerca de la vertical
  float error = angulo - ANGULO_EQUILIBRIO;
  if (!activo && fabs(error) < ANGULO_ARMADO) {
    activo = true;
    integral = 0;
  } else if (activo && fabs(error) > ANGULO_CAIDA) {
    activo = false;
  }

  // 9.5 Control PID. La derivada se toma directo del giroscopio (menos ruido que derivar el ángulo).
  //     Inclinado hacia adelante -> PWM positivo -> las ruedas avanzan para ponerse bajo el centro de masa.
  int pwm = 0;
  if (activo) {
    integral = constrain(integral + error * dt, -INTEGRAL_MAX, INTEGRAL_MAX);
    float u = KP * error + KI * integral + KD * vel;
    pwm = salidaAPWM(u);
  }

  // 9.6 Actuar sobre los motores (solo en MODO_BALANCEO)
  if (MODO == MODO_BALANCEO) moverMotores(pwm);
  else detener();
  digitalWrite(LED, activo);          // LED encendido = robot dentro del rango de equilibrio

  // 9.7 Enviar datos cada 4 ciclos (50 Hz) para no saturar el puerto serie
  if (++contadorImpresion >= 4) {
    contadorImpresion = 0;
    Serial.print(F("angAcc:"));  Serial.print(angAcc, 1);
    Serial.print(F(" angulo:")); Serial.print(angulo, 1);
    Serial.print(F(" vel:"));    Serial.print(vel, 1);
    Serial.print(F(" pwm:"));    Serial.println(pwm);
  }
}
