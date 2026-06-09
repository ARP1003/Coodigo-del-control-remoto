#include <TFT_eSPI.h>
#include <SPI.h>
#include <WiFi.h>
#include <esp_now.h>

TFT_eSPI tft = TFT_eSPI();

// COLORES Y ESTÉTICA

#define COLOR_FONDO    TFT_BLACK
#define COLOR_TEXTO    TFT_WHITE
#define COLOR_ON       TFT_GREEN
#define COLOR_OFF      TFT_RED
#define COLOR_ACCENT   TFT_CYAN

// JOYSTICK

#define JOY_X      35
#define JOY_Y      34
#define JOY_SW     32
#define CENTRO_X   2734
#define CENTRO_Y   2675
#define UMBRAL     900

// DIRECCIONES Y MODOS

#define STOP        0
#define ADELANTE    1
#define ATRAS       2
#define IZQUIERDA   3
#define DERECHA     4

#define MANUAL      0
#define MTTO        1

// BOTONES Y PINES

#define BTN_MODO   25
#define BTN_VEL    26
#define BTN_LIMP   17
#define BTN_MOTOR  16
#define LED_CONEXION 27
#define BAT_ADC      33

enum EstadoSistema {
    INICIO,
    CONECTANDO,
    ESPERANDO_MODO,
    MENU_MODOS,
    MODO_MANUAL,
    MODO_MANTENIMIENTO
};

EstadoSistema estadoActual = INICIO;
EstadoSistema estadoAnterior = MODO_MANTENIMIENTO;

// VARIABLES DE ESTADO

bool conectado = false;
bool motorON = false;
bool limpiezaON = false;
bool bombaON = false;     // Agregada
bool rodilloON = false;   // Agregada

bool enMenuVelocidad = false;
int opcionMenu = 0;
int velocidad = 75;

// ADC Y BATERÍA

float joyXFiltrado = CENTRO_X;
float joyYFiltrado = CENTRO_Y;
float voltajeADC = 0.0;
float voltajeBateria = 0.0;
int porcentajeBateria = 100;
int bateriaAnterior = 100;

bool eventoIzquierda = false;
bool eventoDerecha = false;
bool eventoSW = false;
bool joyBloqueado = false;
bool swBloqueado = false;

bool btnModo = false;
bool btnVel = false;
bool btnLimp = false;
bool btnMotor = false;
bool bloqueoMotor = false;
bool bloqueoLimp = false;
bool holdVelDetectado = false;

unsigned long tiempoInicio = 0;
unsigned long ultimoUpdate = 0;
unsigned long tiempoInicioVel = 0;
unsigned long tiempoInicioModo = 0;
bool holdModoDetectado = false;

// ESP NOW

typedef struct {
    int velocidad;
    int direccion;
    bool motorON;
    bool limpiezaON;
    bool bombaON;
    bool rodilloON;
    int modo;
} DatosControl;

DatosControl datosEnviar;

// CALLBACK ENVIO ESP NOW

void OnDataSent(const wifi_tx_info_t *info,
                esp_now_send_status_t status)
{
    if (status == ESP_NOW_SEND_SUCCESS)
    {
        conectado = true;

        digitalWrite(LED_CONEXION, HIGH);
    }
    else
    {
        conectado = false;

        digitalWrite(LED_CONEXION, LOW);

        estadoActual = CONECTANDO;

        estadoAnterior = INICIO;
    }
}

unsigned long ultimoEnvio = 0;
int direccionActual = STOP;

uint8_t robotMAC[] = {0x30, 0x76, 0xF5, 0xEE, 0xF7, 0x3C};

// SETUP

void setup() {
    Serial.begin(115200);
    pinMode(JOY_SW, INPUT_PULLUP);
    pinMode(BTN_MODO, INPUT_PULLUP);
    pinMode(BTN_VEL, INPUT_PULLUP);
    pinMode(BTN_LIMP, INPUT_PULLUP);
    pinMode(BTN_MOTOR, INPUT_PULLUP);
    pinMode(LED_CONEXION, OUTPUT);
    digitalWrite(LED_CONEXION, LOW);

    analogReadResolution(12);
    analogSetPinAttenuation(JOY_X, ADC_11db);
    analogSetPinAttenuation(JOY_Y, ADC_11db);
    analogSetPinAttenuation(BAT_ADC, ADC_11db);

    tft.init();
    tft.setRotation(3);
    tft.fillScreen(TFT_BLACK);
    mostrarBienvenida();

    tiempoInicio = millis();
    WiFi.mode(WIFI_STA);
    if (esp_now_init() == ESP_OK) {
        Serial.println("ESP NOW OK");
    }

    esp_now_peer_info_t peerInfo;
    memset(&peerInfo, 0, sizeof(peerInfo));
    memcpy(peerInfo.peer_addr, robotMAC, 6);
    peerInfo.channel = 0;
    peerInfo.encrypt = false;
    esp_now_add_peer(&peerInfo);
    esp_now_register_send_cb(OnDataSent);
}

void loop() {
    leerJoystick();
    leerBotones();
    leerBateria();
    manejarEstados();
    manejarModoManual();
    manejarModoMantenimiento();
    manejarCambioModo();
    actualizarBateriaLoop();

    if (millis() - ultimoEnvio >= 50) {
        ultimoEnvio = millis();
        enviarDatosESPNow();
    }
}

// [Funciones leerJoystick, leerBotones, leerBateria, etc. se mantienen igual]
void leerJoystick() {
    joyXFiltrado = (joyXFiltrado * 0.7) + (analogRead(JOY_X) * 0.3);
    joyYFiltrado = (joyYFiltrado * 0.7) + (analogRead(JOY_Y) * 0.3);

    int joyX = (int)joyXFiltrado;
    int joyY = (int)joyYFiltrado;

    eventoIzquierda = false;
    eventoDerecha = false;
    eventoSW = false;

    int deltaX = joyX - CENTRO_X;
    int deltaY = joyY - CENTRO_Y;

    int absX = abs(deltaX);
    int absY = abs(deltaY);

    // ZONA MUERTA

    if (absX < 400 && absY < 400) {
        joyBloqueado = false;
        direccionActual = STOP;
    }

    // MENU MODOS / MENU VELOCIDAD

    if (estadoActual == MENU_MODOS || enMenuVelocidad) {

        if (!joyBloqueado && absX > absY) {

            if (deltaX > UMBRAL) {
                eventoIzquierda = true;
                joyBloqueado = true;
            }

            if (deltaX < -UMBRAL) {
                eventoDerecha = true;
                joyBloqueado = true;
            }
        }
    }

    // MODO MANUAL

    if (estadoActual == MODO_MANUAL && motorON && !enMenuVelocidad) {

        if (!joyBloqueado) {

            // EJE Y -> ADELANTE / ATRAS

            if (absY > absX) {

                if (deltaY > UMBRAL) {
                    direccionActual = ATRAS;
                    joyBloqueado = true;
                }

                if (deltaY < -UMBRAL) {
                    direccionActual = ADELANTE;
                    joyBloqueado = true;
                }
            }

            // EJE X -> GIROS

            else {

                if (deltaX > UMBRAL) {
                    direccionActual = IZQUIERDA;
                    joyBloqueado = true;
                }

                if (deltaX < -UMBRAL) {
                    direccionActual = DERECHA;
                    joyBloqueado = true;
                }
            }
        }
    }

    // MODO MANTENIMIENTO

    if (estadoActual == MODO_MANTENIMIENTO && !joyBloqueado && absY > absX) {

        if (deltaY > UMBRAL) {
            direccionActual = ATRAS;
            joyBloqueado = true;
        }

        if (deltaY < -UMBRAL) {
            direccionActual = ADELANTE;
            joyBloqueado = true;
        }
    }

    // BOTON JOYSTICK

    if (!digitalRead(JOY_SW)) {

        if (!swBloqueado) {
            eventoSW = true;
            swBloqueado = true;
        }

    } else {

        swBloqueado = false;
    }
}

void leerBotones() {
    btnModo = !digitalRead(BTN_MODO);
    btnVel = !digitalRead(BTN_VEL);
    btnLimp = !digitalRead(BTN_LIMP);
    btnMotor = !digitalRead(BTN_MOTOR);
}

void leerBateria() {

    static int ultimoPorcentaje = 100;

    long suma = 0;

    // Promedio de 10 lecturas
    for (int i = 0; i < 10; i++) {
        suma += analogRead(BAT_ADC);
    }

    int adc = suma / 10;

    // Voltaje ADC
    voltajeADC = ((float)adc / 4095.0) * 3.3;

    // Voltaje real batería
    voltajeBateria = voltajeADC * 1.4;

    // Conversión a porcentaje
    int nuevoPorcentaje = map((int)(voltajeBateria * 100),
                              270, 420,
                              0, 100);

    nuevoPorcentaje = constrain(nuevoPorcentaje, 0, 100);

    // SOLO actualizar si la batería bajó
    if (nuevoPorcentaje < ultimoPorcentaje) {
        ultimoPorcentaje = nuevoPorcentaje;
    }

    porcentajeBateria = ultimoPorcentaje;
}

void actualizarBateriaLoop() {
    if (estadoActual != MODO_MANUAL && estadoActual != MODO_MANTENIMIENTO) return;
    if (millis() - ultimoUpdate >= 500) {
        ultimoUpdate = millis();
        if (!enMenuVelocidad && abs(porcentajeBateria - bateriaAnterior) >= 2) {
            bateriaAnterior = porcentajeBateria;
            actualizarBateria();
        }
    }
}

void actualizarBateria() {
    int y = 85;
    tft.fillRect(250, y + 10, 70, 20, TFT_BLACK);
    tft.setTextColor(TFT_WHITE, TFT_BLACK);
    tft.drawString(String(porcentajeBateria) + "%", 275, y + 15, 2);
}

// GESTIÓN DE ESTADOS

void manejarEstados()
{
    switch (estadoActual)
    {
   
        // INICIO

        case INICIO:

            if (millis() - tiempoInicio >= 2000)
            {
                estadoActual = CONECTANDO;
            }

        break;

        // CONECTANDO

        case CONECTANDO:

            if (estadoAnterior != CONECTANDO)
            {
                tft.fillScreen(TFT_BLACK);

                mostrarConectando();

                digitalWrite(LED_CONEXION, LOW);

                estadoAnterior = CONECTANDO;
            }

            // SOLO AVANZA SI HAY CONEXION REAL

            if (conectado)
            {
                digitalWrite(LED_CONEXION, HIGH);

                estadoActual = ESPERANDO_MODO;
            }

        break;

        // ESPERANDO MODO

        case ESPERANDO_MODO:

            if (estadoAnterior != ESPERANDO_MODO)
            {
                tft.fillScreen(TFT_BLACK);

                mostrarEsperandoModo();

                estadoAnterior = ESPERANDO_MODO;
            }

            if (btnModo)
            {
                estadoActual = MENU_MODOS;
            }

        break;

        // MENU MODOS

        case MENU_MODOS:

            if (estadoAnterior != MENU_MODOS)
            {
                dibujarMenuBase();

                actualizarSeleccion();

                estadoAnterior = MENU_MODOS;
            }

            if (eventoIzquierda)
            {
                opcionMenu = 0;

                actualizarSeleccion();
            }

            if (eventoDerecha)
            {
                opcionMenu = 1;

                actualizarSeleccion();
            }

            if (eventoSW)
            {
                if (opcionMenu == 0)
                {
                    estadoActual = MODO_MANUAL;
                }
                else
                {
                    estadoActual = MODO_MANTENIMIENTO;
                }
            }

        break;

        // MODO MANUAL

        case MODO_MANUAL:

            if (estadoAnterior != MODO_MANUAL)
            {
                motorON = false;

                limpiezaON = false;

                dibujarBaseManual();

                actualizarVelocidad();

                actualizarBateria();

                actualizarMotor();

                actualizarLimpieza();

                estadoAnterior = MODO_MANUAL;
            }

        break;

        // MODO MTTO

        case MODO_MANTENIMIENTO:

            if (estadoAnterior != MODO_MANTENIMIENTO)
            {
                bombaON = false;

                rodilloON = false;

                mostrarMantenimiento();

                actualizarBateria();

                estadoAnterior = MODO_MANTENIMIENTO;
            }

        break;
    }
}
void manejarModoManual() {
    if (estadoActual != MODO_MANUAL) return;
    if (btnMotor && !bloqueoMotor && !enMenuVelocidad) { motorON = !motorON; actualizarMotor(); bloqueoMotor = true; }
    if (!btnMotor) bloqueoMotor = false;
    if (btnLimp && !bloqueoLimp && !enMenuVelocidad) { limpiezaON = !limpiezaON; actualizarLimpieza(); bloqueoLimp = true; }
    if (!btnLimp) bloqueoLimp = false;

    if (btnVel) {
        if (tiempoInicioVel == 0) tiempoInicioVel = millis();
        if ((millis() - tiempoInicioVel >= 2000) && !holdVelDetectado) {
            holdVelDetectado = true; enMenuVelocidad = true; dibujarMenuVelocidad();
        }
    } else { tiempoInicioVel = 0; holdVelDetectado = false; }

    if (enMenuVelocidad) {
        if (eventoIzquierda) { velocidad = constrain(velocidad - 5, 0, 100); actualizarMenuVelocidad(); }
        if (eventoDerecha) { velocidad = constrain(velocidad + 5, 0, 100); actualizarMenuVelocidad(); }
        if (eventoSW) {
            enMenuVelocidad = false; dibujarBaseManual(); actualizarVelocidad(); actualizarBateria(); actualizarMotor(); actualizarLimpieza();
        }
    }
}

void manejarModoMantenimiento()
{
    if (estadoActual != MODO_MANTENIMIENTO)
        return;

    // BOTON LIMPIEZA → RODILLO

    if (btnLimp && !bloqueoLimp)
    {
        rodilloON = !rodilloON;

        actualizarRodillo();

        bloqueoLimp = true;
    }

    if (!btnLimp)
    {
        bloqueoLimp = false;
    }

    // BOTON MOTOR → BOMBA

    if (btnMotor && !bloqueoMotor)
    {
        bombaON = !bombaON;

        actualizarBomba();

        bloqueoMotor = true;
    }

    if (!btnMotor)
    {
        bloqueoMotor = false;
    }
}

void manejarCambioModo() {
    if ((estadoActual != MODO_MANUAL && estadoActual != MODO_MANTENIMIENTO) || enMenuVelocidad) return;
    if (btnModo) {
        if (tiempoInicioModo == 0) tiempoInicioModo = millis();
        if ((millis() - tiempoInicioModo >= 2000) && !holdModoDetectado) {
            holdModoDetectado = true; limpiarEstados(); estadoActual = MENU_MODOS; estadoAnterior = INICIO;
        }
    } else { tiempoInicioModo = 0; holdModoDetectado = false; }
}

void limpiarEstados() {
    enMenuVelocidad = motorON = limpiezaON = bombaON = rodilloON = false;
    joyBloqueado = swBloqueado = holdVelDetectado = holdModoDetectado = bloqueoMotor = bloqueoLimp = false;
    direccionActual = STOP;
}

// PANTALLAS Y DIBUJO

void mostrarBienvenida() { tft.setTextDatum(MC_DATUM); tft.drawString("BIENVENIDO", 160, 125, 4); }
void mostrarConectando() { tft.setTextDatum(MC_DATUM); tft.drawString("CONECTANDO...", 160, 125, 4); }
void mostrarEsperandoModo() { tft.setTextDatum(MC_DATUM); tft.drawString("PRESIONA", 160, 110, 4); tft.drawString("BOTON MODO", 160, 145, 4); }

void dibujarMenuBase() {
    tft.fillScreen(TFT_BLACK);
    tft.drawRect(8, 75, 304, 120, TFT_WHITE);
    tft.drawFastHLine(8, 120, 304, TFT_WHITE);
    tft.drawFastHLine(8, 165, 304, TFT_WHITE);
    tft.drawString("< > mover", 80, 135, 2);
    tft.drawString("|", 145, 135, 2);
    tft.drawString("click seleccionar", 215, 135, 2);
}

void actualizarSeleccion() {
    int yTexto = 93;
    tft.fillRect(20, yTexto - 10, 280, 25, TFT_BLACK);
    if (opcionMenu == 0) {
        tft.fillRect(35, yTexto - 8, 90, 20, TFT_WHITE);
        tft.setTextColor(TFT_BLACK, TFT_WHITE);
    } else tft.setTextColor(TFT_WHITE, TFT_BLACK);
    tft.drawString("[ MANUAL ]", 80, yTexto, 2);

    if (opcionMenu == 1) {
        tft.fillRect(150, yTexto - 8, 130, 20, TFT_WHITE);
        tft.setTextColor(TFT_BLACK, TFT_WHITE);
    } else tft.setTextColor(TFT_WHITE, TFT_BLACK);
    tft.drawString("[ MANTENIMIENTO ]", 215, yTexto, 2);
}

void dibujarBaseManual() {
    tft.fillScreen(TFT_BLACK);
    tft.drawRect(8, 75, 304, 120, TFT_WHITE);
    tft.drawFastHLine(8, 120, 304, TFT_WHITE);
    tft.drawFastHLine(8, 165, 304, TFT_WHITE);
    tft.drawFastVLine(78, 75, 45, TFT_WHITE);
    tft.drawFastVLine(165, 75, 45, TFT_WHITE);
    tft.drawFastVLine(245, 75, 45, TFT_WHITE);
    tft.setTextColor(TFT_WHITE, TFT_BLACK);
    tft.drawString("MANUAL", 50, 100, 2);
}

void actualizarVelocidad() { tft.fillRect(85, 85, 70, 20, TFT_BLACK); tft.setTextColor(TFT_WHITE, TFT_BLACK); tft.drawString("VEL " + String(velocidad) + "%", 120, 100, 2); }
void actualizarMotor() { tft.fillRect(20, 130, 100, 20, TFT_BLACK); tft.setTextColor(TFT_WHITE, TFT_BLACK); tft.drawString("MOTOR: " + String(motorON ? "ON" : "OFF"), 80, 135, 2); }
void actualizarLimpieza() { tft.fillRect(145, 130, 140, 20, TFT_BLACK); tft.setTextColor(TFT_WHITE, TFT_BLACK); tft.drawString("LIMPIEZA: " + String(limpiezaON ? "ON" : "OFF"), 210, 135, 2); }

void dibujarMenuVelocidad() {
    tft.fillScreen(TFT_BLACK);
    tft.drawRect(10, 80, 304, 120, TFT_WHITE);
    tft.drawFastHLine(10, 120, 304, TFT_WHITE);
    tft.drawFastHLine(10, 165, 304, TFT_WHITE);
    actualizarMenuVelocidad();
    tft.drawString("< > ajustar", 80, 135, 2);
    tft.drawString("click guardar", 210, 135, 2);
}

void actualizarMenuVelocidad() {
    tft.fillRect(20, 85, 290, 30, TFT_BLACK);
    tft.setTextColor(TFT_WHITE, TFT_BLACK);
    tft.drawString("VELOCIDAD: " + String(velocidad) + "%", 80, 100, 2);
    tft.drawRect(180, 92, 90, 14, TFT_WHITE);
    tft.fillRect(182, 94, map(velocidad, 0, 100, 0, 86), 10, TFT_WHITE);
}

void mostrarMantenimiento() {
    tft.fillScreen(TFT_BLACK);
    tft.drawRect(8, 75, 304, 120, TFT_WHITE);
    tft.drawFastHLine(8, 120, 304, TFT_WHITE);
    tft.drawFastHLine(8, 165, 304, TFT_WHITE);
    tft.drawFastVLine(78, 75, 45, TFT_WHITE);
    tft.drawFastVLine(165, 75, 45, TFT_WHITE);
    tft.drawFastVLine(245, 75, 45, TFT_WHITE);
    tft.setTextColor(TFT_WHITE, TFT_BLACK);
    tft.drawString("MTTO.", 50, 100, 2);
    tft.drawString("VEL --", 125, 100, 2);
    tft.drawLine(180, 97, 225, 97, TFT_WHITE);
    actualizarBateria(); actualizarBomba(); actualizarRodillo();
}

// 3. CAMBIADA actualizarBomba()
void actualizarBomba() {
    tft.fillRect(20, 130, 110, 20, TFT_BLACK);
    tft.setTextColor(TFT_WHITE, TFT_BLACK);
    tft.drawString("BOMBA: " + String(bombaON ? "ON" : "OFF"), 70, 135, 2);
}

// 4. CAMBIADA actualizarRodillo()
void actualizarRodillo() {
    tft.fillRect(150, 130, 140, 20, TFT_BLACK);
    tft.setTextColor(TFT_WHITE, TFT_BLACK);
    tft.drawString("RODILLO: " + String(rodilloON ? "ON" : "OFF"), 210, 135, 2);
}

// 5. CAMBIADA sección de envío
void enviarDatosESPNow() {
    datosEnviar.modo = (estadoActual == MODO_MANUAL) ? MANUAL : MTTO;
    datosEnviar.velocidad = velocidad;
    datosEnviar.motorON = motorON;
    datosEnviar.limpiezaON = limpiezaON;
    
    // MTTO - Usando las nuevas variables
    datosEnviar.bombaON = bombaON;
    datosEnviar.rodilloON = rodilloON;
    
    datosEnviar.direccion = direccionActual;
    esp_now_send(robotMAC, (uint8_t *) &datosEnviar, sizeof(datosEnviar));
}
