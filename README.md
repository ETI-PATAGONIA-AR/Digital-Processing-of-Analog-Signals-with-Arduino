### FILTROS DIGITALES EN ARDUINO
## IMPLEMENTACIÓN DE FILTROS PASABAJOS Y PASAALTOS POR SOFTWARE (DSP)

### INTRODUCCIÓN

En el mundo de la electrónica, los sensores suelen enfrentarse a dos grandes enemigos:
_- El ruido eléctrico de alta frecuencia, que hace que las lecturas oscilen sin control._
_- El desplazamiento de la línea base o DC offset, es decir, cambios lentos o niveles fijos que dificultan detectar variaciones rápidas._

Tradicionalmente, estos problemas se resolvían soldando resistencias y condensadores para crear filtros analógicos. Sin embargo, gracias al Procesamiento Digital de Señales (DSP), es posible replicar este comportamiento directamente en el sketch de Arduino, sin necesidad de agregar componentes físicos.
En este tutorial aprenderás a sustituir componentes analógicos por ecuaciones de diferencias y a implementar:
_- Filtros Pasabajos (Low-Pass)_
_- Filtros Pasaaltos (High-Pass)_

Finalmente, se aplicarán ambos filtros en un caso real: el monitoreo de ritmo cardíaco, donde la limpieza de la señal es la diferencia entre un dato útil y un valor aleatorio.

### A — IMPLEMENTACIÓN DE FILTROS DIGITALES**

Para implementar filtros pasabajos y pasaaltos por software en Arduino, se sustituyen los componentes físicos (resistencias, capacitores y amplificadores operacionales) por ecuaciones matemáticas que procesan la señal muestreada digitalmente.
A continuación se presentan implementaciones de filtros digitales de primer orden.


**FILTRO PASABAJOS (LOW-PASS FILTER)**

Este filtro permite el paso de frecuencias bajas y atenúa el ruido de alta frecuencia. Es ideal para suavizar lecturas de sensores ruidosos.

_**Ecuación:**_
_y[n] = α · x[n] + (1 − α) · y[n−1]_

_**Donde:**_
_x[n]   = lectura actual del ADC_
_y[n−1] = valor filtrado anterior_
_α      = factor de suavizado (0 a 1)_

Un valor pequeño de α genera un filtrado más agresivo, mientras que un valor grande permite una respuesta más rápida.

------------------------------------------------------------
EJEMPLO EN ARDUINO
------------------------------------------------------------
```cpp
float alpha = 0.1;
float filteredValue = 0;

void loop()
  {
  int rawValue = analogRead(A0);
  filteredValue = (alpha * rawValue) + ((1.0 - alpha) * filteredValue);
  Serial.println(filteredValue);
  delay(10);
  }
```
**FILTRO PASAALTOS (HIGH-PASS FILTER)**

Este filtro permite el paso de frecuencias altas y bloquea la componente continua (DC) o cambios lentos de la señal.

**_Ecuación:_**
_y[n] = α · (y[n−1] + x[n] − x[n−1])_

------------------------------------------------------------
EJEMPLO EN ARDUINO
------------------------------------------------------------
```cpp
float alpha = 0.8;
float prevX = 0;
float filteredY = 0;

void loop()
 {
  int currentX = analogRead(A0);
  filteredY = alpha * (filteredY + currentX - prevX);
  prevX = currentX;
  Serial.println(filteredY);
  delay(10);
 }
```

_**CONSIDERACIONES IMPORTANTES**_

**_- Tiempo de muestreo:_**
 _ La frecuencia de corte del filtro digital depende del intervalo de tiempo entre muestras. Para mayor precisión se recomienda utilizar micros() o temporizadores._

**_- Cálculo del coeficiente α:_**
  _Si se conoce la frecuencia de corte deseada (fc) y el tiempo de muestreo (dt):_
  _α = dt / (RC + dt)_
  _RC = 1 / (2πfc)_

**_- Librerías:_**
  Para filtros más complejos existen librerías como Arduino-Filters.


### B — DE LA TEORÍA A LA PRÁCTICA

El siguiente ejemplo toma una lectura analógica y aplica simultáneamente un Filtro Pasabajos (LPF) y un Filtro Pasaaltos (HPF).

------------------------------------------------------------
EJEMPLO EN ARDUINO
------------------------------------------------------------
```cpp
float alphaLPF = 0.15;
float filteredLPF = 0;

float alphaHPF = 0.85;
float prevRawValue = 0;
float filteredHPF = 0;

const int sensorPin = A0;

void setup()
  {
  Serial.begin(115200);
  filteredLPF = analogRead(sensorPin);
  prevRawValue = filteredLPF;
  }

void loop()
  {
  int rawValue = analogRead(sensorPin);
  filteredLPF = (alphaLPF * rawValue) + ((1.0 - alphaLPF) * filteredLPF);
  filteredHPF = alphaHPF * (filteredHPF + rawValue - prevRawValue);
  prevRawValue = rawValue;
  Serial.print("Original:");
  Serial.print(rawValue);
  Serial.print(",");
  Serial.print("PasaBajos:");
  Serial.print(filteredLPF);
  Serial.print(",");
  Serial.print("PasaAltos:");
  Serial.println(filteredHPF);
  delay(10);
}
```

### C — USOS PRÁCTICOS

_- Acelerómetros:_
  _El pasabajos filtra vibraciones mecánicas para detectar inclinación real._

_- Audio digital:_
  _El pasabajos puede utilizarse como control de tono._

_- Sensores de flexión:_
  _Evita movimientos erráticos en sistemas robóticos._


**MONITOREO DE RITMO CARDÍACO (PPG)**
En sensores de pulso infrarrojo, la señal es extremadamente ruidosa.

Aplicando:
- Filtro Pasabajos: elimina ruido blanco y alta frecuencia.
- Filtro Pasaaltos: elimina el offset DC y centra la señal en cero.

Esto permite detectar los latidos independientemente de la luz ambiental.
Veamos un codigo de ejemplo completo con deteccion de BPM

------------------------------------------------------------
EJEMPLO EN ARDUINO
------------------------------------------------------------
```cpp
float alphaLPF = 0.2;
float alphaHPF = 0.95;

float filteredLPF = 0;
float filteredHPF = 0;
float prevLPF = 0;

const float threshold = 20.0;
bool pulseDetected = false;
unsigned long lastBeatTime = 0;
float bpm = 0;

void setup()
 {
  Serial.begin(115200);
 }

void loop()
  {
  int rawValue = analogRead(A0);
  filteredLPF = (alphaLPF * rawValue) + ((1.0 - alphaLPF) * filteredLPF);
  filteredHPF = alphaHPF * (filteredHPF + filteredLPF - prevLPF);
  prevLPF = filteredLPF;
  if (filteredHPF > threshold && !pulseDetected)
   {
    pulseDetected = true;
    unsigned long currentTime = millis();
    unsigned long duration = currentTime - lastBeatTime;
    if (duration > 300)
      {
      bpm = 60000.0 / duration;
      lastBeatTime = currentTime;
      }
    }
  if (filteredHPF < (threshold * 0.8))
    {
    pulseDetected = false;
    }
  Serial.print("Señal_Limpia:");
  Serial.print(filteredHPF);
  Serial.print(",");
  Serial.print("Umbral:");
  Serial.print(threshold);
  Serial.print(",");
  Serial.print("BPM:");
  Serial.println(bpm);
  delay(10);
}
```
### DETALLES FINALES

- Validación temporal evita falsos positivos.
- Histéresis previene múltiples detecciones por ruido.
- El BPM puede suavizarse aplicando un filtro pasabajos adicional.


### FUENTE:
**ebook:** Proyectos ARDUINO desde CERO  
**Autor:** ETI Patagonia - prof.martintorres@educ.ar
