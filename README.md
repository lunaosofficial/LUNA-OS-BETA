# 🌙 LUNA OS BETA (for Arduino MEGA 2560)

**LUNA OS BETA** è un mini sistema operativo testuale completo e interattivo progettato da zero per **Arduino MEGA 2560**. Include gestione multi-utente permanente su memoria EEPROM, stazione meteo in tempo reale, utility di sistema, 9 giochi arcade e un motore di aggiornamento firmware tramite codici Update!

---

## 🛡️ Supporto & Aggiornamenti Garantiti (2026 - 2028)
Questo progetto riceverà **2 anni di aggiornamenti ufficiali garantiti (fino a Dicembre 2028)** con nuove app, nuovi giochi arcade, effetti sonori e supporto per altri sensori!

* **v10.5-BETA (Dicembre 2026):** Prima release pubblica con Multi-Utente EEPROM, LUNA Meteo (DHT11), 9 Giochi Arcade, Audio Buzzer e sistema Codici Update.
* **v11.0 (In arrivo):** *Prossimo aggiornamento in sviluppo...*

---

## ✨ Caratteristiche Principali
* **👤 Sistema Multi-Utente Permanente (EEPROM):** Salva fino a 4 profili utente con nome e password facoltativa anche quando la scheda viene spenta o scollegata.
* **🌡️ LUNA Meteo Live:** Rilevazione in tempo reale di Temperatura (°C), Umidità (%) e previsione climatica tramite sensore **DHT11** (digitando `meteo` nel menu).
* **🔊 Motore Audio Buzzer:** Effetti sonori, melodie dei giochi e 4 modalità audio selezionabili nelle Impostazioni (*Mono*, *Stereo*, *Bass Boost* e *Muto*).
* **🎮 9 Giochi Arcade Integrati:** *Space Dodge*, *Dungeon 2D*, *Highway Racer*, *Duello Riflessi*, *Tris vs AI*, *Simon Says*, *Crack the Code*, *Sasso Carta Forbice* e *Nyan Cat Rainbow*.
* **🛠️ App & Utility:** *LUNA Browser 3.0*, *Piano Interattivo (Note 1-8)*, *Calcolatrice*, *Blocco Note*, *Diagnostica CPU/RAM* e *Generatore Casuale*.
* **🚀 Sistema Update & Gestione App:** Installa nuove funzionalità extra tramite **Codici Update** con barra di avanzamento animata, oppure disinstallale per liberare spazio.

---

## 🔌 Schema Collegamenti Hardware (Pinout MEGA 2560)

| Componente | Piedini Modulo | Pin Arduino MEGA 2560 |
| :--- | :--- | :--- |
| **Buzzer Passivo** | `+` / `-` | `Pin 8` / `GND` |
| **Sensore DHT11** | `S` (Segnale) / `+` / `-` | `Pin 2` / `5V` / `GND` |
| **Joystick (Opzionale)** | `VRx` / `VRy` / `SW` / `+5V` / `GND` | `A0` / `A1` / `Pin 4` / `5V` / `GND` |

---

## 📦 Librerie Richieste
Prima di compilare lo sketch su **Arduino IDE**, installa dal *Gestore Librerie*:
1. **`DHT sensor library`** (by Adafruit)
2. **`Adafruit Unified Sensor`**
*(La libreria `EEPROM.h` è già inclusa di serie in Arduino IDE).*

---

## 🚀 Guida all'Avvio Rapido
1. Scarica il file `luna_os_beta.ino` da questa repository e aprilo con **Arduino IDE**.
2. Seleziona **Strumenti → Scheda → Arduino Mega or Mega 2560** e la porta **COM** corretta.
3. Clicca su **Carica**.
4. Apri il **Monitor Seriale** impostato su **`9600 baud`** e **`A capo (Newline)`**.
5. Al primo avvio segui la configurazione guidata per creare il tuo primo profilo personale!

---

## 🔄 Come Installare gli Aggiornamenti (Update Code)
LUNA OS supporta pacchetti di aggiornamento sbloccabili direttamente dal sistema senza dover riscrivere il codice:
1. Dal menu principale, entra in **Impostazioni (`18`)**.
2. Seleziona l'opzione **`4` (Update Code)**.
3. Inserisci un **Codice Update ufficiale** rilasciato negli aggiornamenti di questa repository per avviare l'installazione animata e sbloccare nuove app e funzioni!

---
*Progetto ideato e sviluppato da **Simone** (`@lunaosofficial`).*
