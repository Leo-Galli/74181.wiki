# Manuale Utente – Simulatore ALU 74181

## Introduzione

Il **Simulatore ALU 74181** è un programma realizzato in linguaggio C conforme allo standard C99, ideato per riprodurre in modo realistico il funzionamento del celebre chip **Texas Instruments 74181**, una delle prime Unità Aritmetiche e Logiche (ALU) integrate della storia.  

Questo componente rappresentò un passo fondamentale nello sviluppo dei microprocessori e delle architetture di calcolo moderne. Con il simulatore è possibile sperimentare direttamente, in un ambiente software semplice e multipiattaforma, le stesse funzioni logiche e aritmetiche che caratterizzavano le ALU dei computer degli anni ’70.

Il simulatore amplia le capacità del chip originale fino a **32 bit**, utilizzando una configurazione in cascata di 8 unità collegate in modalità **PIPO (Parallel-In Parallel-Out)**. Questa scelta consente di comprendere non solo le operazioni di base, ma anche i principi di propagazione del **carry**, la sincronizzazione tramite **clock** e la gestione dei segnali logici in sistemi paralleli.

È pensato per un utilizzo accessibile a tutti, anche a chi non ha conoscenze avanzate di elettronica o programmazione, e si rivolge a:
- studenti di informatica e ingegneria elettronica;
- appassionati di retrocomputing;
- utenti curiosi di esplorare i fondamenti del calcolo digitale.

---

## 1. Avvio del programma

### Requisiti

- Sistema operativo: Windows 7 o successivo, qualsiasi distribuzione Linux, macOS.  
- Compilatore C compatibile con lo standard C99 (GCC, Clang o MinGW).  
- Non sono necessarie librerie o dipendenze esterne.

### Installazione e compilazione

1. Clonare il repository ufficiale:
   ```bash
   git clone https://github.com/Leo-Galli/74181.git
   cd 74181
   ```
2. Compilare il codice sorgente:
   ```bash
   gcc main.c -o simulatore
   ```
3. Avviare l’eseguibile:
   ```bash
   ./simulatore       # Linux / macOS
   simulatore.exe     # Windows
   ```

Dopo l’avvio, comparirà l’interfaccia principale, ispirata all’estetica dei terminali storici.  

---

## 2. Menu principale

All’apertura, il simulatore mostra una schermata introduttiva in **ASCII art**, seguita dal menu delle funzioni principali.

```
╔════════════════════════════════════════════════════════════╗
║                ________|          |________                ║
║               |       /   ||||||   \\      |               ║
║               |     ,'              `.     |               ║
║               |   ,'                  `.   |               ║
║               | ,'   ||||||||||||||||   `. |               ║
║               ,'  /____________________\\  `.              ║
║              /______________________________\\             ║
║             |                                |             ║
║             |                                |             ║
║             |                                |             ║
║             |________________________________|             ║
║               |____________________------__|               ║
║                                                            ║
║   ,----------------------------------------------------,   ║
║   | [][][][][]  [][][][][]  [][][][]  [][__]  [][][][] |   ║
║   |                                                    |   ║
║   |  [][][][][][][][][][][][][][_]    [][][]  [][][][] |   ║
║   |  [_][][][][][][][][][][][][][ |   [][][]  [][][][] |   ║
║   | [][_][][][][][][][][][][][][]||     []    [][][][] |   ║
║   | [__][][][][][][][][][][][][__]    [][][]  [][][]|| |   ║
║   |   [__][________________][__]              [__][]|| |   ║
║   `----------------------------------------------------'   ║
║                                                            ║
║                    SIMULATORE ALU 74181                    ║
║                                                            ║
╠════════════════════════════════════════════════════════════╣
║    1. Operazioni Logiche (ALU 74181 - Singolo)             ║
║    2. Operazioni Logiche (ALU 74181 - Singolo con clock)   ║
║    3. Operazioni Algebriche                                ║
║    4. Convertitore Binario → Decimale                      ║
║    5. Convertitore Decimale → Binario                      ║
║    6. ALU in Modalità PIPO (32 bit - 8x74181)              ║
║    7. ALU in Modalità PIPO (32 bit - 8x74181 con clock)    ║
║    8. Visualizza Memoria                                   ║
║    9. Calcolo del Clock                                    ║
║    0. Esci                                                 ║
╚════════════════════════════════════════════════════════════╝
```

Per eseguire un’operazione è sufficiente digitare il numero corrispondente e premere **Invio**.  
Il programma accetta esclusivamente valori numerici da 0 a 9, garantendo la massima semplicità d’uso.

---

## 3. Operazioni principali

### 3.1 – Operazioni Logiche (ALU Singolo)

Questa modalità riproduce il comportamento di **un singolo chip 74181 a 4 bit**.  
L’utente inserisce i valori dei due operandi A e B in formato binario, il segnale di **carry-in (Cn)**, la **modalità** (0 per aritmetica, 1 per logica) e i **segnali di controllo S0–S3** che determinano l’operazione da eseguire.

L’output mostra:
- Il risultato binario a 4 bit (F0–F3).
- I flag di stato (Carry-out, Propagate, Generate, e A=B).
- Una rappresentazione leggibile del risultato in decimale.

Il risultato viene salvato automaticamente nel file `risultati_alu_74181.txt` e nella memoria interna del programma.

Questa sezione permette di capire come un’ALU decide, bit per bit, le operazioni logiche come **AND**, **OR**, **XOR** e i complementi logici. È ideale per esperimenti di base e per comprendere la differenza tra logica booleana e aritmetica binaria.

---

### 3.2 – Operazioni Logiche con Clock

Analoga alla precedente, ma introduce un **ritardo temporale di 2 secondi**.  
Questo ritardo simula la propagazione fisica dei segnali elettrici all’interno di un chip reale, rendendo l’esperienza più vicina al funzionamento di una ALU effettiva.  

È utile per studiare i tempi di reazione e la latenza nelle operazioni digitali.

---

### 3.3 – Operazioni Algebriche

Il simulatore include una calcolatrice integrata in grado di gestire:
- somme e sottrazioni sequenziali;
- moltiplicazioni e divisioni con controllo degli errori;
- espressioni complesse con parentesi e operatori misti.

Esempio di input accettato:
```
(10 + 5) * 3 - 4
```

Il risultato viene analizzato e validato da un parser interno per garantire la correttezza dell’espressione. Tutti i risultati sono salvati in `risultato_operazione.txt`.

Questa funzione non emula direttamente la logica della 74181, ma integra il simulatore con una calcolatrice estesa utile per test e confronti numerici.

---

### 3.4 – Convertitore Binario → Decimale

Converte una sequenza binaria (massimo 32 bit) in numero decimale.  
L’utente può digitare direttamente la sequenza o fornirla in un file `input_bin.txt`.

Esempio:
```
Input: 1101
Output: 13
```

Il programma verifica che l’input contenga solo caratteri validi (`0` e `1`), mostrando un messaggio d’errore in caso contrario.

---

### 3.5 – Convertitore Decimale → Binario

Esegue l’operazione inversa della precedente.  
Inserendo un numero intero non negativo, il simulatore restituisce la sua rappresentazione binaria senza zeri iniziali superflui.

Esempio:
```
Input: 25
Output: 11001
```

Il risultato è salvato in `risultati_bin.txt`.  
Questa funzione è utile per familiarizzare con la rappresentazione dei numeri nei sistemi digitali.

---

### 3.6 – ALU in Modalità PIPO (32 bit - 8x74181)

Questa modalità è un’estensione diretta del funzionamento dell’ALU a 4 bit.  
Otto chip 74181 virtuali sono collegati in cascata, ognuno dei quali gestisce 4 bit. Insieme costituiscono un sistema a **32 bit** in grado di elaborare numeri interi molto grandi.

L’utente inserisce due operandi decimali (A e B), i segnali di controllo e il carry iniziale. Il simulatore esegue tutte le operazioni necessarie, includendo la **propagazione del carry** e la sincronizzazione parallela dei registri.

Il risultato, espresso sia in binario sia in decimale, viene memorizzato in `risultati_alu32.txt`.

---

### 3.7 – ALU PIPO (32 bit) con Clock

Questa modalità è identica alla precedente ma aggiunge un ritardo temporale controllato.  
Simula così un sistema hardware con tempi di elaborazione realistici, utile per esperimenti di sincronizzazione e temporizzazione dei segnali.

---

### 3.8 – Visualizza Memoria

Il simulatore memorizza ogni risultato calcolato in una struttura dinamica gestita tramite `malloc` e `realloc`.  
Selezionando questa opzione è possibile visualizzare l’intera cronologia delle operazioni eseguite, comprese le conversioni e i risultati intermedi.

La memoria viene ampliata automaticamente quando si raggiunge la capacità massima e viene liberata in modo sicuro all’uscita dal programma.

---

### 3.9 – Calcolo del Clock

Il modulo di rilevamento del clock analizza il processore host e calcola la durata media di un ciclo di clock.  
A seconda del sistema operativo, utilizza diverse fonti:
- `/proc/cpuinfo` su Linux,
- il registro di sistema su Windows,
- il comando `sysctl` su macOS.

Il valore ottenuto viene confrontato con un database interno di CPU note per stimare la frequenza.  
Se la CPU non è riconosciuta, il simulatore assume una frequenza predefinita di 1 GHz.  

Viene quindi simulata una sequenza di 1000 cicli di clock, utile per test di prestazioni e temporizzazione.

---

## 4. Input da file

Il simulatore può ricevere input da file di testo, una modalità utile per automatizzare test e sessioni di calcolo.  

| Funzione | File di input | Formato |
|-----------|---------------|---------|
| ALU 4-bit | `input_alu.txt` | `Cn: <0>`<br>`M: <1>`<br>`A0: <1>`<br>`B0: <0>` |
| ALU 32-bit | `input_alu32.txt` | `Operando A: <255>`<br>`Operando B: <128>` |
| Bin → Dec | `input_bin.txt` | `Numero Binario: <1101>` |
| Dec → Bin | `input_dec.txt` | `Numero Decimale: <13>` |

Ogni riga deve rispettare il formato `<etichetta>: <valore>` e racchiudere il valore tra parentesi angolari.  
Se un file richiesto non esiste, il programma ne genera automaticamente uno con valori di esempio.

---

## 5. Salvataggio dei risultati

Ogni operazione produce un file di output aggiornato con l’ultimo risultato:

| Tipo di operazione | File di output |
|--------------------|----------------|
| ALU 4-bit | `risultati_alu_74181.txt` |
| ALU 32-bit | `risultati_alu32.txt` |
| Conversione bin→dec | `risultati_dec.txt` |
| Conversione dec→bin | `risultati_bin.txt` |
| Operazioni algebriche | `risultato_operazione.txt` |

Tutti i file vengono sovrascritti a ogni esecuzione, in modo da contenere sempre i dati più recenti e coerenti con la sessione attuale.

---

## 6. Compatibilità e portabilità

Il simulatore è completamente multipiattaforma.  
Adatta automaticamente le funzioni di sistema a seconda dell’ambiente di esecuzione, utilizzando:

- `nanosleep` su sistemi Unix-like,  
- `Sleep` su Windows,  
- `popen` o `_popen` per la lettura dei comandi di sistema.

Testato con successo su:
- Ubuntu 22.04 e Fedora 38;  
- Windows 10 e 11 con MinGW e MSVC;  
- macOS Ventura e Sonoma.

---

## 7. Risoluzione dei problemi

**Il programma non parte su Windows:** assicurarsi che MinGW o un compilatore C compatibile sia installato e presente nel PATH.  
**I file di output non vengono trovati:** vengono salvati nella stessa cartella dell’eseguibile.  
**Il simulatore si chiude immediatamente:** eseguire il programma da terminale per leggere eventuali messaggi d’errore.  
**Errori nei file di input:** controllare che i valori siano racchiusi tra parentesi `< >` e che i nomi delle etichette siano esatti.  
**Rallentamenti evidenti:** disattivare le modalità con clock (opzioni 2 e 7) per una risposta immediata.

---

## 8. Approfondimenti e note storiche

Il chip **74181** fu progettato da Texas Instruments nel 1970 e rappresentò una rivoluzione: per la prima volta, un’unità aritmetico-logica completa poteva essere integrata in un singolo circuito.  

Veniva utilizzato in sistemi come il **PDP-11**, e fu un punto di riferimento nello sviluppo dei primi microprocessori.  
Il simulatore ripropone fedelmente le sue funzioni principali, offrendo la possibilità di comprendere i principi base di ogni CPU moderna.

---

## 9. Autore e licenza

- **Autore**: Leonardo Galli  
- **Ultimo aggiornamento**: 30 ottobre 2025  
- **Licenza**: [GNU GPL v3.0](https://www.gnu.org/licenses/gpl-3.0.html)  
- **Repository ufficiale**: [https://github.com/Leo-Galli/74181](https://github.com/Leo-Galli/74181)

Il codice è open source e può essere liberamente studiato, modificato e distribuito secondo i termini della licenza GPL-3.0.

---

## 10. Conclusione

Il **Simulatore ALU 74181** è uno strumento didattico e sperimentale che permette di osservare, comprendere e manipolare il comportamento logico-aritmetico di un chip storico in un contesto moderno.  
La chiarezza dell’interfaccia e la semplicità d’uso lo rendono adatto a ogni tipo di utente, dall’appassionato al principiante, consentendo di riscoprire i fondamenti dell’elaborazione digitale attraverso un’esperienza interattiva e fedele ai principi originali del calcolo elettronico.
