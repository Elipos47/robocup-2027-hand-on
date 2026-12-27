# Firmware protocollo seriale v1.1

Firmware Arduino Mega 2560 + L298N per il protocollo definito in
`docs/architecture/SERIAL_PROTOCOL.md`.

**Stato:** compilato; protocollo verificato a banco (P1). B0 parziale: rotazione a 255, stop X
con ack 3,7-3,9 ms e watchdog a 1004,9-1008,3 ms con PWM 150/255 e timeout 1000 ms; a 150 i
motori ronzavano senza ruotare. Freno/coast e ripetizione da completare. Firmware riportato a
movimento disabilitato. B1-1: handshake, heartbeat, status, log JSONL e stop X verificati su
Raspberry Pi 5 con il firmware sicuro (`docs/testing/B1_INTEGRATION_TEST.md`). B1-2: comandi
motori a 255 con gate, ack, stop e rotazione confermata dall'operatore; firmware sicuro
ripristinato. B1-3: HC-SR04 e BNO085 letti nello status, con bit di validita'
(`docs/testing/B1_SENSORS_TEST.md`).

## Cablaggio

| Segnale L298N | Pin Mega 2560 |
|---|---:|
| `ENA` | 12 |
| `IN1` | 22 |
| `IN2` | 23 |
| `ENB` | 13 |
| `IN3` | 24 |
| `IN4` | 25 |

Mappa verificata: canale A = ruota destra, canale B = ruota sinistra. La polarita' di entrambi i
canali e' invertita nel firmware. Alimentazione motori separata dall'Arduino, con GND comune.
La batteria motori va su `+12`/`GND` del L298N; il morsetto `5V` e' l'uscita del 7805 (jumper
inserito) o il rail logico, non un ingresso di potenza.

## Build e upload

```sh
bash scripts/build.sh
arduino-cli upload -p /dev/ttyACM0 --fqbn arduino:avr:mega firmware/rcj2027
```

Apri il Serial Monitor a **115200 baud**.

## Configurazione di sicurezza

Configurazione sicura di riferimento (movimento disabilitato: `D` risponde
`E,MOTION_DISABLED`, mentre `X` funziona sempre):

```cpp
const bool BENCH_MOTION_ENABLED = false;
const uint8_t PWM_MAX = 0;                 // 0 = disabilitato
const unsigned long WATCHDOG_TIMEOUT_MS = 0;  // 0 = disabilitato
```

Configurazione attuale in `rcj2027.ino` per il line following F0:

```cpp
const bool BENCH_MOTION_ENABLED = true;
const uint8_t PWM_MAX = 130;
const unsigned long WATCHDOG_TIMEOUT_MS = 1000;
```

`PWM_MAX = 130` corrisponde a `LOW_SPEED_CONFIG.pwm_max`: il controller di linea comanda
valori tra 70 e 130, quindi il firmware accetta tutti i comandi del seguilinea e rifiuta
con `E,BAD_RANGE` eventuali valori oltre 130. Se si alza `--pwm-limit` oltre 130 va alzato
anche `PWM_MAX`. `WATCHDOG_TIMEOUT_MS = 1000` e' l'unico timeout misurato a banco
(stop a 1004,9-1008,3 ms, B0). Dopo le prove ripristinare la configurazione sicura.

I valori `PWM_MAX` e `WATCHDOG_TIMEOUT_MS` non sono definitivi di gara: vanno registrati
in `docs/MEASUREMENT_LOG.md` quando scelti come definitivi.

## Montaggio IMU

Il BNO085 e' montato con gli assi fisici pitch e roll scambiati rispetto al telaio. La
correzione e' nel firmware, non nel sensore:

```cpp
const bool IMU_SWAP_PITCH_ROLL = true;
const bool IMU_INVERT_PITCH = false;
const bool IMU_INVERT_ROLL = false;
```

`IMU_SWAP_PITCH_ROLL` scambia i due valori dopo la conversione dal quaternione. Se il modulo
viene rimontato, questi flag vanno riverificati con i test pitch/roll. Non sono una calibrazione
di fabbrica del BNO085.

## Test del protocollo senza movimento

Nel Serial Monitor:

- baud **115200**;
- line ending **Newline** (oppure **Both NL & CR**): con "No line ending" il firmware non
  riceve il frame e non risponde;
- copia i frame esatti, comprese le lettere maiuscole e il checksum.

Frame da inviare:

| Frame | Risposta attesa |
|---|---|
| `V,1*4B` | `V,1,ARDUINO_MEGA,1*61` |
| `H,1*55` | nessun ack; aggiorna il watchdog |
| `D,1,100,100*59` | `E,MOTION_DISABLED*38` |
| `X,2*46` | `K,2*55` |
| `Z,3,90*60` | `E,SERVO_UNVERIFIED*76` |

Dopo `V` il firmware invia un frame `A` ogni 100 ms:

```text
A,<sequence>,-1,0,0,0,<status>*HH
```

- `distance_mm = -1`: HC-SR04 senza eco valida; bit 0 `SONAR_VALID` se la distanza e' valida;
- `yaw_mdeg`, `pitch_mdeg`, `roll_mdeg`: BNO085 game rotation vector in milligradi; bit 1
  `IMU_VALID` se il campione e' recente. Pitch/roll sono scambiati sul montaggio e corretti nel
  firmware; la convenzione dei segni resta da validare;
- bit 2 dello status: motori attivi;
- bit 3: watchdog scattato.

Per un handshake automatico, senza digitare il checksum:

```sh
cd software
python3 -m rcj2027 --port /dev/ttyACM0 --duration 5 --run-id prova-001
```

Il comando aspetta il boot del Mega, invia `V`, mantiene `H` ogni 200 ms, registra gli status e
chiude con `X`. Senza `--duration` la sessione dura 5 s. Non invia `D`.

Se la tastiera non produce maiuscole, usa la console interattiva: accetta i payload in
minuscolo e aggiunge il checksum da solo.

```sh
cd software
python3 -m rcj2027 --port /dev/ttyACM0 --interactive --run-id prova-001
```

Esempi: `v,1`, `h,1`, `x,2`, `d,1,100,100`. Scrivi `quit` per uscire.

## Errori comuni

| Risposta | Significato |
|---|---|
| `E,UNKNOWN_COMMAND` | lettera del tipo minuscola o comando non riconosciuto |
| `E,BAD_CHECKSUM` | frame o checksum copiato male |
| `E,BAD_FORMAT` | campi mancanti, ordine sbagliato o newline assente |
| `E,MOTION_DISABLED` | movimento disabilitato o handshake `V` mancante |
| nessuna risposta | firmware di test motori ancora caricato, line ending sbagliato o porta occupata |

## Test B0 con movimento

1. Imposta la configurazione di banco qui sopra.
2. Ricompila e carica con le **ruote sollevate**.
3. Invia `V,1*4B`, poi `H,1*55`, poi `D,1,100,100*59`: i motori devono partire e rispondere `K,1*56`.
4. Continua a inviare `H` almeno ogni secondo; i motori restano attivi.
5. Smetti di inviare `H`: dopo il timeout il firmware ferma i motori e invia
   `E,WATCHDOG_STOP*2B`.
6. Invia `X,2*46` per lo stop manuale; risposta `K,2*55`.
7. Misura il tempo reale tra l'ultimo `H` e l'arresto e registralo nel registro misure.
8. Riporta `BENCH_MOTION_ENABLED` a `false` prima dell'uso normale.

Se `D` supera `PWM_MAX`, il firmware risponde `E,BAD_RANGE` e non muove i motori.

## Note

- Il servo non e' implementato: `Z` risponde `E,SERVO_UNVERIFIED`.
- HC-SR04 e BNO085 sono letti e riportati nello status; pitch/roll sono scambiati sul montaggio
  e corretti nel firmware. La distanza di riferimento del sonar e la convenzione dei segni IMU
  restano da calibrare (`docs/testing/B1_SENSORS_TEST.md`).
- Il firmware non usa `String`: buffer e memoria sono statici.
- Il watchdog e' attivo solo con `WATCHDOG_TIMEOUT_MS > 0` e motori in movimento.
