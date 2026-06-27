# Sistema de riego automático con Raspberry Pi Pico 2 W
## Guía completa: de los principios físicos al proyecto terminado

> Nivel: principiante con conocimientos de programación  
> Placa: Raspberry Pi Pico 2 W (RP2350)  
> Lenguaje: MicroPython  
> Tiempo estimado: 3–5 sesiones de 1–2 horas

---

## ¿Qué vamos a construir?

Un sistema que:
1. **Lee** la humedad del suelo cada cierto tiempo
2. **Decide** si la planta necesita agua (umbral configurable)
3. **Activa** la bomba de agua mediante el módulo relé
4. **Apaga** la bomba después de un tiempo definido
5. **Repite** el ciclo indefinidamente

Es decir: lógica de control real, sensores reales, actuadores reales. Exactamente lo que hacen los sistemas de riego industriales, en miniatura.

---

## ⚠️ Advertencias de seguridad ANTES de empezar

### El relé y la corriente alterna (PELIGRO REAL)
El módulo relé JQC3F-05VDC-C tiene dos "mundos":
- **Lado de baja tensión** (los 3 pines: VCC, GND, IN): conectado a tu Pico. Completamente seguro, trabaja a 5V.
- **Lado de alta tensión** (los 3 tornillos azules: COM, NC, NO): puede conmutar hasta 250V AC y 10A. **Esto puede matar.**

**En este proyecto SOLO usamos el relé para controlar la bomba de agua (3–5V DC)**. Los tornillos azules van a conectarse a la batería (portapilas) y la bomba — no a ningún enchufe de la pared. De esta forma es 100% seguro.

Regla de oro: **NUNCA conectes los tornillos azules a un cable de 220V** hasta que tengas experiencia sólida en electrónica y sepas exactamente lo que estás haciendo.

### La Pico solo da 3.3V en sus pines GPIO
- Los pines GPIO de la Pico toleran máximo **3.3V**.
- La bomba necesita **3 a 5V** y consume bastante corriente — nunca la alimentes directo desde un pin GPIO. La alimentas desde la batería, y la Pico solo "le da la orden" al relé.
- El módulo relé actúa como intermediario: recibe la señal de 3.3V de la Pico y conmuta un circuito separado que alimenta la bomba.

---

## Parte 1: Los componentes en detalle

### 1.1 Raspberry Pi Pico 2 W — Tu cerebro

**¿Qué es?**  
Un microcontrolador. No es una computadora completa (no tiene sistema operativo, pantalla, ni teclado). Es un chip especializado en ejecutar un único programa y controlar pines físicos. Tu Pico 2 W tiene:
- Chip **RP2350** (2 núcleos ARM Cortex-M33 a 150 MHz)
- **520 KB** de RAM
- **4 MB** de memoria flash (donde vive tu programa)
- **WiFi + Bluetooth** (módulo Infineon CYW43439, el escudo plateado)
- **26 pines GPIO** utilizables
- **3 pines ADC** (GPIO 26, 27, 28) — leen voltajes analógicos de 0 a 3.3V
- **Funciona a 3.3V** en sus pines (¡importante!)

**¿Cómo se alimenta?**  
- Vía **USB** (del cable a la computadora): 5V que el regulador interno convierte a 3.3V
- Vía el pin **VSYS** (pin 39): acepta entre 1.8V y 5.5V
- Vía el pin **VBUS** (pin 40): exactamente 5V (viene del USB)

**Pines clave que vamos a usar:**
```
Pin 36 — 3V3(OUT): salida regulada de 3.3V (para alimentar módulos)
Pin 38 — GND: tierra (referencia de 0V)
Pin 39 — VSYS: entrada de alimentación externa
Pin 40 — VBUS: 5V del USB (para alimentar el relé)
GPIO 26 (Pin 31) — ADC0: lectura analógica del sensor de humedad
GPIO 15 (Pin 20) — digital output: señal al relé
```

---

### 1.2 Sensor de humedad de suelo — Tus "ojos" en la tierra

**¿Cómo funciona físicamente?**

El sensor tiene dos partes:
- **La sonda** (el PCB negro con dos patas metálicas que van en la tierra): mide la resistencia eléctrica del suelo.
- **El módulo azul** (la placa con el potenciómetro y los LEDs): convierte esa resistencia en una señal eléctrica útil.

**El principio físico:** La tierra seca no conduce bien la electricidad (alta resistencia). La tierra húmeda, al tener agua con minerales disueltos, conduce mucho mejor (baja resistencia). El sensor aplica una pequeña diferencia de voltaje entre las dos patas y mide cuánta corriente pasa. Más corriente = tierra más húmeda.

**Las dos salidas del módulo azul:**

1. **AO (Analog Output):** Una señal de voltaje continuo entre 0V y 3.3V (o VCC). Cuanto más seca la tierra, más alto el voltaje. Este es el que vamos a leer con el ADC de la Pico para obtener valores precisos.

2. **DO (Digital Output):** Solo HIGH o LOW. El potenciómetro azul del módulo ajusta el "umbral": si la humedad está por debajo del umbral → DO da HIGH; si está por encima → DO da LOW. Es como un interruptor de humedad.

**Para este proyecto usamos AO** porque nos da valores precisos (0–65535 en el ADC de 16 bits de la Pico 2).

**Los LEDs del módulo azul:**
- **PWR-LED** (rojo): encendido = el módulo tiene alimentación. Si no enciende, hay un problema de conexión.
- **DO-LED** (verde): encendido = la humedad superó el umbral del potenciómetro.

**Los pines del módulo azul (4 pines):**
```
VCC  → alimentación (3.3V desde la Pico)
GND  → tierra
DO   → salida digital (no la usamos en este proyecto)
AO   → salida analógica (la conectamos al ADC de la Pico)
```

**Limitación importante:** Este tipo de sensor se corroe con el tiempo si está siempre energizado en tierra húmeda. Para prolongar su vida, lo encenderemos solo en el momento de la medición.

---

### 1.3 Módulo relé — El interruptor controlado por software

**¿Qué es un relé?**

Un relé es un **interruptor electromagnético**. Tiene una bobina (electroimán) que, cuando recibe corriente, genera un campo magnético que mueve físicamente un interruptor mecánico. Esto permite que un circuito de baja potencia (tu Pico con 3.3V) controle un circuito de alta potencia (la bomba con 5V de la batería) sin que estén eléctricamente conectados.

**¿Por qué es necesario?**  
La Pico puede dar máximo ~12 mA por pin GPIO. La bomba de agua puede consumir 200–500 mA. Si la conectaras directo al pin, lo quemarías. El relé es el "buffer" de potencia.

**El módulo JQC3F-05VDC-C que tenés:**
- La bobina del relé necesita **5V** para activarse (por eso se llama 05VDC).
- El circuito de control del módulo (el transistor y el optoacoplador) acepta la señal de **3.3V** de la Pico en el pin IN.
- Tiene **aislamiento eléctrico** entre el lado de control y el lado de potencia.

**Pines de control (lado izquierdo con 3 pines):**
```
VCC → 5V (VBUS de la Pico, pin 40)
GND → tierra
IN  → señal de control (GPIO de la Pico, 3.3V)
```

**¿Cuándo se activa?**  
Este módulo es de tipo **activo en bajo (active LOW)**. Eso quiere decir:
- Pin IN en LOW (0V) → relé ACTIVADO (la bomba enciende)
- Pin IN en HIGH (3.3V) → relé DESACTIVADO (la bomba apagada)

Es el comportamiento inverso al que uno esperaría. Hay que tenerlo en cuenta en el código.

**Terminales de carga (los 3 tornillos azules, lado derecho):**
```
COM (Common)  → el "centro" del interruptor
NC  (Normally Closed)  → conectado a COM cuando el relé está INACTIVO
NO  (Normally Open)    → conectado a COM cuando el relé está ACTIVO
```

Para encender la bomba cuando el relé se activa, conectamos la bomba entre **COM y NO**.

**Los LEDs del módulo relé:**
- **LED rojo** (电源/Fuente): módulo alimentado correctamente.
- **LED verde** (开关/Interruptor): relé activado (bobina energizada). Escuchás un "click" mecánico cuando cambia de estado.

---

### 1.4 Bomba de agua — Tu actuador

**¿Cómo funciona?**

Es una mini bomba DC (corriente continua) submersible. Tiene un motor eléctrico que hace girar una pequeña turbina dentro de una carcasa plástica sellada. Al girar la turbina, crea presión negativa en la entrada y positiva en la salida, empujando el agua a través de la manguera.

**Especificaciones típicas de este tipo de bomba:**
- Voltaje de operación: **3V a 5V DC**
- Corriente: 100–300 mA (dependiendo del voltaje y la carga)
- Flujo: ~80–120 L/hora a máxima potencia

**Los cables:**
- **Rojo**: positivo (+)
- **Negro**: negativo (−, GND)

**Importante:** La bomba es submersible — su motor está sellado. Podés sumergirla en agua. La manguera transparente que tiene conectada es por donde sale el agua.

**¿Por qué no la conectamos directo a la batería con un cable?**  
Porque así no tendríamos control. El microcontrolador decide CUÁNDO activarla. El relé es la "llave" que el microcontrolador puede abrir o cerrar por software.

---

### 1.5 Portapilas 4×AA — Tu fuente de energía portátil

**¿Cuánto voltaje da?**

Cada pila AA tiene 1.5V. Con 4 pilas en serie: 4 × 1.5V = **6V**.

Pero espera — la bomba dice que trabaja entre 3V y 5V. ¿6V no es demasiado?

Hay dos opciones:
1. Usar **3 pilas AA** (4.5V) — dentro del rango seguro de la bomba ✓
2. Usar **4 pilas AA** (6V) pasando por la fuente de protoboard que regula a 5V ✓

En este proyecto usamos la **fuente de protoboard (HW-131)** para regular el voltaje a exactamente 5V.

---

### 1.6 Fuente de protoboard HW-131 — El regulador de voltaje

**¿Qué hace?**

Toma la entrada (de la batería o un adaptador DC) y entrega voltaje regulado y estable a los rieles de tu protoboard. Tiene dos canales independientes, cada uno seleccionable entre **3.3V**, **5V** u **OFF**.

**¿Por qué es útil?**

- Las baterías entregan voltaje variable (bajan a medida que se descargan). Los circuitos electrónicos necesitan voltaje estable.
- Puede alimentar tanto la bomba (5V) como los módulos (3.3V) desde la misma fuente.

**Pines y jumpers:**
- Jumper izquierdo: selecciona el voltaje del riel izquierdo de la protoboard (OFF / 3.3V / 5V)
- Jumper derecho: selecciona el voltaje del riel derecho (OFF / 3.3V / 5V)
- Puerto USB: entrada de hasta 5V (desde un cargador USB)
- Conector DC Jack: entrada de hasta 12V (desde un adaptador externo)

**Para este proyecto:** conectamos la batería (6V) al DC Jack y ponemos ambos jumpers en **5V**.

---

## Parte 2: Diagrama de conexiones

### Esquema general del circuito

```
[Portapilas 4×AA (6V)]
       |
       ↓
[HW-131 Fuente Protoboard] → Riel + (5V) → VCC del relé (JQC)
                           → Riel − (GND) → GND del relé
                                          → GND de la Pico (pin 38)
                                          → GND del sensor de humedad

[Pico 2W]
  3V3 (Pin 36) → VCC del sensor de humedad
  GPIO 26 (Pin 31) → AO del sensor de humedad
  GPIO 15 (Pin 20) → IN del módulo relé
  VBUS (Pin 40) → VCC del módulo relé (requiere 5V)
  GND (Pin 38) → GND compartido

[Módulo Relé]
  COM → Cable negro (−) de la bomba
  NO  → Riel − (GND) de la fuente

[Bomba de agua]
  Cable rojo (+) → Riel + (5V) de la fuente
  Cable negro (−) → NO del relé (pasa por COM cuando se activa)
```

### Tabla de conexiones pin a pin

| Desde | Hacia | Cable |
|---|---|---|
| Pico 3V3 (pin 36) | Sensor AO: VCC | Rojo |
| Pico GND (pin 38) | Sensor AO: GND | Negro |
| Sensor AO: AO | Pico GPIO 26 (pin 31) | Amarillo |
| Pico VBUS (pin 40) | Relé: VCC | Rojo |
| Pico GND (pin 38) | Relé: GND | Negro |
| Pico GPIO 15 (pin 20) | Relé: IN | Naranja |
| Fuente 5V (+) | Bomba: rojo (+) | Rojo |
| Fuente GND (−) | Relé: COM | Negro |
| Relé: NO | Bomba: negro (−) | Negro |

### ⚠️ Nota sobre la conexión del relé al VBUS

El relé necesita 5V para activar su bobina. La Pico solo tiene 3.3V en los pines GPIO, pero el pin **VBUS** (pin 40) expone los 5V que vienen del USB. Si la Pico está conectada a la computadora, VBUS tiene 5V.

**Alternativa:** Si quieres que el sistema funcione sin USB (solo con la batería), el módulo HW-131 a 5V puede alimentar tanto la Pico (por VSYS) como el relé.

---

## Parte 3: El código MicroPython paso a paso

### Versión 1 — Prueba de cada componente por separado

Antes de armar el sistema completo, probamos cada parte:

**3.1 — Prueba del sensor de humedad (leer AO)**

```python
from machine import ADC, Pin
from time import sleep

# GPIO 26 = ADC0 en la Pico
sensor_humedad = ADC(Pin(26))

while True:
    # read_u16() devuelve un número entre 0 y 65535
    # 0 = 0V (tierra muy húmeda)
    # 65535 = 3.3V (tierra muy seca)
    valor_raw = sensor_humedad.read_u16()
    
    # Convertimos a porcentaje de humedad (invertido: más voltaje = más seco)
    porcentaje = 100 - (valor_raw / 65535 * 100)
    
    print(f"Raw: {valor_raw} | Humedad aprox: {porcentaje:.1f}%")
    sleep(1)
```

Ejecutá este código y observá los valores:
- Sujetá la sonda en el aire → valor alto (tierra "seca", ~65000)
- Tocá la sonda con un dedo húmedo → valor baja
- Metela en tierra húmeda → valor baja más

Anotá los valores que obtenés para tierra seca y tierra húmeda de tu planta. Esos son tus umbrales personalizados.

---

**3.2 — Prueba del relé (encender y apagar sin la bomba)**

Primero probá el relé SIN conectar la bomba. Escuchás un "click" cuando se activa.

```python
from machine import Pin
from time import sleep

# GPIO 15 como salida digital
rele = Pin(15, Pin.OUT)

# El relé es ACTIVO EN BAJO:
# Pin HIGH (1) = relé desactivado (estado normal)
# Pin LOW  (0) = relé activado (bomba encendería)

# Iniciamos con relé desactivado (seguridad)
rele.value(1)
print("Relé: OFF (estado inicial seguro)")
sleep(2)

for i in range(3):
    print(f"Ciclo {i+1}: activando relé...")
    rele.value(0)   # activo en bajo = encendido
    sleep(1)        # espera 1 segundo
    
    print(f"Ciclo {i+1}: desactivando relé...")
    rele.value(1)   # HIGH = apagado
    sleep(1)

print("Prueba terminada")
```

Deberías escuchar 3 clicks dobles (uno al activar, otro al desactivar).

---

**3.3 — Prueba de la bomba (con el relé)**

Con la bomba conectada y metida en agua (¡siempre en agua antes de encenderla!):

```python
from machine import Pin
from time import sleep

rele = Pin(15, Pin.OUT)
rele.value(1)  # estado inicial: relé OFF, bomba apagada

print("Iniciando prueba de bomba...")
print("ASEGURATE de que la bomba esté sumergida en agua")
sleep(3)

print("Encendiendo bomba por 3 segundos...")
rele.value(0)  # activa relé → enciende bomba
sleep(3)

print("Apagando bomba...")
rele.value(1)  # desactiva relé → apaga bomba

print("Prueba completada")
```

**⚠️ NUNCA corras la bomba en seco** (sin agua). El motor se sobrecalienta y se daña en segundos.

---

### Versión 2 — Sistema de riego completo

```python
"""
Sistema de riego automático
Pico 2W + Sensor de humedad + Módulo relé + Bomba de agua

Lógica:
1. Cada INTERVALO_LECTURA segundos, lee la humedad
2. Si la humedad está por debajo de UMBRAL_SECO, activa la bomba
3. La bomba corre por TIEMPO_RIEGO segundos
4. Espera PAUSA_TRAS_RIEGO segundos antes de la próxima lectura
   (para que el agua se distribuya antes de medir de nuevo)
5. Repite
"""

from machine import ADC, Pin
from time import sleep, time

# ─── CONFIGURACIÓN (ajustá estos valores a tu planta) ────────────────────────

# GPIO del sensor de humedad (AO conectado a ADC0 = GPIO 26)
PIN_SENSOR = 26

# GPIO del relé
PIN_RELE = 15

# Umbral de "tierra seca" (0–65535)
# Valores más altos = tierra más seca
# Ajustá según tu calibración del sensor
UMBRAL_SECO = 40000   # si el valor supera esto, la tierra está seca

# Cuántos segundos deja correr la bomba cada vez
TIEMPO_RIEGO = 5      # segundos

# Cada cuánto revisa la humedad (en segundos)
INTERVALO_LECTURA = 30  # 30 segundos entre lecturas

# Cuánto esperar después de regar antes de volver a medir
# Importante: el agua tarda en distribuirse en el suelo
PAUSA_TRAS_RIEGO = 60  # 60 segundos de espera tras regar

# ─── INICIALIZACIÓN DE HARDWARE ──────────────────────────────────────────────

sensor = ADC(Pin(PIN_SENSOR))
rele = Pin(PIN_RELE, Pin.OUT)

# Estado inicial seguro: relé desactivado, bomba apagada
rele.value(1)

# LED interno de la Pico (para indicar actividad)
led = Pin("LED", Pin.OUT)

# ─── FUNCIONES ───────────────────────────────────────────────────────────────

def leer_humedad():
    """
    Lee el sensor varias veces y devuelve el promedio.
    Múltiples lecturas reducen el ruido eléctrico.
    Retorna: (valor_raw, porcentaje_humedad)
    """
    lecturas = []
    for _ in range(5):
        lecturas.append(sensor.read_u16())
        sleep(0.1)
    
    promedio = sum(lecturas) / len(lecturas)
    porcentaje = 100 - (promedio / 65535 * 100)
    return int(promedio), round(porcentaje, 1)


def activar_bomba(segundos):
    """
    Activa la bomba por el tiempo indicado.
    Usa el relé (activo en bajo).
    """
    print(f"  → Bomba ENCENDIDA por {segundos} segundos")
    led.on()
    rele.value(0)   # activa relé → enciende bomba
    sleep(segundos)
    rele.value(1)   # desactiva relé → apaga bomba
    led.off()
    print("  → Bomba APAGADA")


def estado_humedad(valor_raw):
    """Devuelve una descripción del estado de humedad."""
    if valor_raw < 20000:
        return "🌊 Muy húmeda"
    elif valor_raw < 35000:
        return "💧 Húmeda"
    elif valor_raw < UMBRAL_SECO:
        return "😐 Moderada"
    elif valor_raw < 55000:
        return "🌵 Seca"
    else:
        return "⚠️  Muy seca"


# ─── PROGRAMA PRINCIPAL ───────────────────────────────────────────────────────

print("=" * 45)
print("  Sistema de Riego Automático")
print("  Pico 2W + MicroPython")
print("=" * 45)
print(f"  Umbral de riego:    {UMBRAL_SECO}")
print(f"  Tiempo de riego:    {TIEMPO_RIEGO}s")
print(f"  Intervalo lectura:  {INTERVALO_LECTURA}s")
print(f"  Pausa tras riego:   {PAUSA_TRAS_RIEGO}s")
print("=" * 45)
print()

ciclo = 0

while True:
    ciclo += 1
    print(f"─── Ciclo #{ciclo} ───")
    
    # 1. Leer sensor
    valor_raw, porcentaje = leer_humedad()
    estado = estado_humedad(valor_raw)
    
    print(f"  Humedad: {porcentaje}% | Raw: {valor_raw} | {estado}")
    
    # 2. Decidir si regar
    if valor_raw > UMBRAL_SECO:
        print(f"  ⚠️  Tierra seca (raw={valor_raw} > umbral={UMBRAL_SECO})")
        activar_bomba(TIEMPO_RIEGO)
        
        print(f"  Esperando {PAUSA_TRAS_RIEGO}s para que el agua se distribuya...")
        sleep(PAUSA_TRAS_RIEGO)
    else:
        print(f"  ✓  Tierra con suficiente humedad. No riega.")
    
    # 3. Esperar hasta la próxima lectura
    print(f"  Próxima lectura en {INTERVALO_LECTURA}s...")
    print()
    sleep(INTERVALO_LECTURA)
```

---

## Parte 4: Calibración del sensor

Este es el paso más importante para que el sistema funcione bien. Los sensores de humedad varían entre unidades y dependen del tipo de tierra.

### Procedimiento de calibración

1. Corre el código de prueba del sensor (versión 3.1)
2. Anotá los valores en estas condiciones:

| Condición | Valor Raw (0–65535) | Porcentaje |
|---|---|---|
| Sensor en el aire (sin tierra) | ~ | ~ |
| Tierra completamente seca | ~ | ~ |
| Tierra ligeramente húmeda | ~ | ~ |
| Tierra bien regada (tu objetivo) | ~ | ~ |
| Tierra empapada (demasiada agua) | ~ | ~ |

3. Definí tu `UMBRAL_SECO` como el valor entre "ligeramente húmeda" y "seca"

### Ajustar el potenciómetro del módulo azul

El potenciómetro (el tornillo azul en el módulo) controla el umbral del DO (salida digital). Para este proyecto no afecta la salida AO, pero podés ajustarlo para que el LED verde se encienda cuando la tierra está seca — sirve como indicador visual.

Girá el potenciómetro con un destornillador pequeño:
- Sentido horario → umbral más bajo (el LED enciende con menos humedad)
- Sentido antihorario → umbral más alto (el LED enciende solo con tierra muy seca)

---

## Parte 5: Pasar a producción (sin computadora)

Para que el sistema funcione de forma autónoma (sin estar conectado a la PC):

### 5.1 Guardar el código como main.py

En Thonny:
1. Con el código de la versión completa abierto
2. Archivo → Guardar como...
3. Elegí "Raspberry Pi Pico" como destino
4. Nombre: **main.py**

MicroPython ejecuta automáticamente `main.py` cada vez que la Pico se enciende o reinicia.

### 5.2 Alimentar la Pico sin USB

Para que funcione solo con la batería (sin cable USB a la PC), alimentá la Pico a través del pin **VSYS** (pin 39):
- Conectá el + de la fuente HW-131 al 5V del VSYS de la Pico
- Conectá el − al GND de la Pico

**Alternativa más simple:** un cargador USB + power bank. El puerto USB de la Pico acepta alimentación.

---

## Parte 6: Solución de problemas frecuentes

| Problema | Causa probable | Solución |
|---|---|---|
| El sensor siempre da valores altos (tierra "seca") | Sonda no está sumergida / conexión AO incorrecta | Verificar conexión AO → GPIO 26 |
| El relé no hace click | VCC del relé no tiene 5V | Verificar VBUS (pin 40) → VCC relé |
| El relé hace click pero la bomba no enciende | Conexión COM/NO incorrecta o bomba en seco | Verificar cableado COM→bomba negativo, bomba en agua |
| La bomba enciende pero no sube agua | Bomba en seco o manguera bloqueada | Meter bomba en agua, revisar manguera |
| Valores del sensor muy inestables | Ruido eléctrico | El promedio de 5 lecturas ya ayuda; asegurar GND compartido |
| El código corre pero no arranca solo | No está guardado como main.py | Guardar en la Pico como main.py |

---

## Parte 7: Mejoras para seguir aprendiendo

Una vez que el sistema básico funcione, podés agregar:

1. **Pantalla OLED I2C** → mostrar humedad actual y estado en tiempo real
2. **WiFi** → enviar datos a un servidor o recibir alertas por Telegram
3. **Log en archivo** → guardar historial de riegos en la memoria flash
4. **Modo nocturno** → no regar de noche (con un módulo de reloj RTC)
5. **Control por botón** → riego manual además del automático
6. **Múltiples sensores** → monitorear varias plantas a la vez

---

## Checkpoint final

Antes de considerar el proyecto completo, verificá que podés:

- [ ] Leer el sensor de humedad y ver valores que cambian según la humedad real
- [ ] Activar y desactivar el relé por código (escuchar el click)
- [ ] Encender la bomba por tiempo definido y que salga agua
- [ ] Correr el sistema completo con valores de umbral ajustados a tu planta
- [ ] El código corre automáticamente al encender la Pico (guardado como main.py)
- [ ] El sistema funciona sin cable USB (solo con batería + HW-131)

¡Si llegaste hasta acá, tenés un sistema de IoT funcional construido desde cero! 🎉

---

*Guía creada para Raspberry Pi Pico 2 W con MicroPython*  
*Componentes: Sensor humedad suelo, módulo relé JQC3F-05VDC-C, bomba DC, fuente HW-131, portapilas 4×AA*
