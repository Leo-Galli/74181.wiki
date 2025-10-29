# Manuale Utente – Simulatore ALU 74181

## Introduzione

Il **Simulatore ALU 74181** è un ambiente software completo, scritto in linguaggio C conforme allo standard C99, che riproduce fedelmente il comportamento del chip storico **Texas Instruments 74181**, una delle prime Unità Aritmetiche e Logiche (ALU) integrate al mondo. Progettato negli anni '70, il 74181 è stato un componente fondamentale nell’evoluzione delle architetture di calcolo, utilizzato in minicomputer come il PDP-11 e in sistemi embedded dell’epoca.

Questo simulatore non si limita a emulare le 32 funzioni logiche e aritmetiche del chip originale, ma estende le sue capacità a **32 bit** tramite una cascata di 8 unità collegate in modalità **PIPO (Parallel-In Parallel-Out)**, introducendo anche meccanismi di **propagazione del carry** e **sincronizzazione con clock reale**. È pensato per:

- **Scopi didattici**: insegnamento di logica digitale, architettura dei calcolatori e progettazione di CPU.
- **Sperimentazione**: verifica di microistruzioni, analisi di flag (Carry, Zero, Overflow) e studio del comportamento temporale.
- **Retrocomputing**: esplorazione storica di tecnologie che hanno gettato le basi dell’informatica moderna.

Il programma include inoltre strumenti ausiliari come convertitori binario/decimale, una calcolatrice avanzata con parser di espressioni, un sistema di memoria dinamica e un motore di rilevamento hardware multipiattaforma.

---

## Avvio del programma

Per eseguire il simulatore, seguire questi passaggi:

1. Clonare il repository o aprire un ambiente di sviluppo (es. GitHub Codespaces).
2. Compilare il codice sorgente con un compilatore C99-compatibile:
   ```bash
   gcc main.c -o simulatore
   ```
3. Avviare l’eseguibile:
   ```bash
   ./simulatore        # Linux / macOS
   simulatore.exe      # Windows (se necessario)
   ```

> **Requisiti minimi**:  
> - Sistema operativo: Windows 7+, Linux (qualsiasi distribuzione), macOS  
> - Compilatore: GCC, Clang o MinGW  
> - Nessuna libreria esterna richiesta

---

## Menu principale

All’avvio, il programma presenta un’interfaccia testuale ASCII art con un menu strutturato:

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

Per selezionare un’opzione, digitare il numero corrispondente e premere **Invio**. L’input viene validato: solo valori interi da 0 a 9 sono accettati.

---

## Descrizione dettagliata delle opzioni

### 1. Operazioni Logiche (ALU 74181 - Singolo)

Simula un singolo chip **74181 a 4 bit** in tempo reale. L’utente deve fornire:

- **Cn**: Carry-in (0 o 1)
- **M**: Modalità (0 = aritmetica, 1 = logica)
- **A0–A3, B0–B3**: operandi binari (bit meno significativo = A0/B0)
- **S0–S3**: segnali di selezione funzione

L’output include:
- **F0–F3**: risultato a 4 bit
- **A = B**: flag di uguaglianza (1 se tutti i bit coincidono)
- **P (Propagate)** e **G (Generate)**: segnali usati per il carry lookahead
- **Cn+4**: carry-out, utile per collegamenti in cascata

I risultati vengono salvati in memoria dinamica e nel file `risultati_alu_74181.txt` con formattazione ASCII art.

---

### 2. Operazioni Logiche (ALU 74181 - Singolo con clock)

Identica all’opzione 1, ma introduce un **ritardo di 2 secondi** calcolato in base alla frequenza del processore host. Questo ritardo simula il tempo di propagazione del segnale elettrico all’interno del chip reale, rendendo l’esperienza più realistica per studi di temporizzazione e latenza.

---

### 3. Operazioni Algebriche

Una **calcolatrice avanzata** con cinque modalità operative:

1. **Somma sequenziale**: accumula valori finché non viene inserito un carattere non numerico.
2. **Sottrazione sequenziale**: il primo numero è il minuendo; gli altri vengono sottratti in sequenza.
3. **Moltiplicazione sequenziale**: prodotto di una serie di numeri.
4. **Divisione sequenziale**: il primo numero è il dividendo; ogni successivo è un divisore (con controllo per divisione per zero).
5. **Espressione matematica**: valuta espressioni complesse come `(10 + 5) * 2 - 4`, con supporto a parentesi, operatori aritmetici e numeri interi.

Il parser convalida l’espressione prima dell’esecuzione per evitare comandi malevoli. I risultati vengono salvati in `risultato_operazione.txt` e nella memoria interna.

---

### 4. Convertitore Binario → Decimale

Converte una stringa binaria (massimo 32 bit, es. `"1101"`) nel suo equivalente decimale (`13`).  
- **Input manuale**: inserimento diretto da tastiera.  
- **Input da file**: legge da `input_bin.txt` nel formato `Numero Binario: <1101>`.  
- **Validazione**: rifiuta stringhe contenenti caratteri diversi da `0` e `1`.  
- **Output**: mostrato a schermo e salvato in `risultati_dec.txt`.

---

### 5. Convertitore Decimale → Binario

Converte un numero intero non negativo (es. `25`) in rappresentazione binaria (`"11001"`).  
- **Input manuale o da file** (`input_dec.txt`).  
- **Output**: stringa binaria senza zeri iniziali (eccetto per il valore 0).  
- **Salvataggio**: in `risultati_bin.txt`.

---

### 6. ALU in Modalità PIPO (32 bit - 8x74181)

Simula un’ALU a **32 bit** composta da **8 chip 74181 collegati in cascata**. Ogni chip gestisce un nibble (4 bit). I dati vengono caricati in **registri PIPO** (Parallel-In Parallel-Out) implementati con flip-flop SR sincronizzati.

**Input richiesti**:
- Due operandi decimali a 32 bit (es. `4294967295`)
- Segnali di controllo globali: Cn, M, S0–S3

**Funzionalità**:
- Propagazione del carry tra i nibble
- Caricamento parallelo degli operandi nei registri
- Lettura parallela del risultato

Il risultato viene mostrato in formato decimale e salvato in `risultati_alu32.txt`.

---

### 7. ALU in Modalità PIPO (32 bit - 8x74181 con clock)

Identica all’opzione 6, ma con un **ritardo di 2 secondi** basato sulla frequenza del processore host, per simulare il tempo di elaborazione di un sistema reale.

---

### 8. Visualizza Memoria

Mostra lo **storico dei risultati** salvati in un buffer dinamico allocato con `malloc`/`realloc`. Include:

- **Contenuto**: elenco di tutti i valori salvati (carry-out, risultati algebrici, ecc.)
- **Stato della memoria**: numero di celle allocate vs celle utilizzate
- **Espansione automatica**: la memoria raddoppia la capacità quando piena

Questa funzione è utile per il debug e per tracciare la cronologia delle operazioni eseguite durante una sessione.

---

### 9. Calcolo del Clock

Questo modulo rileva automaticamente il processore host e stima la durata di un ciclo di clock:

1. **Rilevamento CPU**:
   - **Linux**: legge `/proc/cpuinfo`
   - **Windows**: consulta il registro di sistema
   - **macOS**: esegue `sysctl -n machdep.cpu.brand_string`

2. **Confronto con database interno**: il programma contiene un elenco di oltre 500 modelli di CPU con frequenze note.

3. **Calcolo**:  
   \[
   \text{Durata ciclo (ns)} = \frac{1}{\text{Frequenza (Hz)}} \times 10^9
   \]

4. **Simulazione**: esegue 1000 cicli di clock virtuali, attendendo il tempo calcolato per ciascuno.

Se la CPU non è riconosciuta, viene usata una frequenza predefinita di 1 GHz.

---

### 0. Esci

Termina il programma in modo sicuro:
- Libera la memoria dinamica allocata (`free(memoria)`)
- Stampa un messaggio di conferma
- Restituisce lo stato di uscita 0 al sistema operativo

---

## Input da file

Il simulatore supporta l’input batch tramite file di testo. Se un file non esiste, viene creato automaticamente con valori di esempio.

| Funzione | File di input | Formato richiesto |
|----------|---------------|-------------------|
| ALU 4-bit | `input_alu.txt` | `Cn: <0>`<br>`M: <1>`<br>`A0: <1>`<br>`B0: <0>`<br>... |
| ALU 32-bit | `input_alu32.txt` | `Operando A: <255>`<br>`Operando B: <128>`<br>`Cn: <0>`<br>`M: <0>`<br>`S0: <1>` ... |
| Bin → Dec | `input_bin.txt` | `Numero Binario: <1101>` |
| Dec → Bin | `input_dec.txt` | `Numero Decimale: <13>` |

I file di input devono rispettare esattamente la sintassi `<etichetta>: <valore>`, dove il valore è racchiuso tra `<` e `>`.

---

## Salvataggio dei risultati

Ogni operazione genera un output persistente:

| Tipo di operazione | File di output |
|--------------------|----------------|
| ALU 4-bit | `risultati_alu_74181.txt` |
| ALU 32-bit | `risultati_alu32.txt` |
| Conversione bin→dec | `risultati_dec.txt` |
| Conversione dec→bin | `risultati_bin.txt` |
| Calcoli algebrici | `risultato_operazione.txt` |

Tutti i file sono sovrascritti ad ogni esecuzione (non in modalità append), garantendo che contengano sempre l’ultimo risultato valido.

In aggiunta, ogni risultato viene inserito in un buffer dinamico accessibile tramite l’opzione 8.

---

## Compatibilità multipiattaforma

Il codice rileva automaticamente il sistema operativo e adatta le chiamate di sistema:

- **Gestione del tempo**: `nanosleep` su Unix-like, `Sleep` su Windows
- **Lettura CPU**: percorsi e comandi specifici per ogni piattaforma
- **Esecuzione comandi**: `popen`/`_popen` con alias per compatibilità

Il programma è stato testato su:
- Ubuntu 22.04, Fedora 38
- Windows 10/11 con MinGW e MSVC
- macOS Ventura e Sonoma

---

## Riferimento operazioni ALU 74181

Il chip 74181 seleziona la funzione tramite i segnali **M**, **Cn** e **S0–S3**. Le tabelle seguenti elencano tutte le 32 operazioni supportate.

### Modalità logica (M = 1)

In questa modalità, il segnale **Cn è ignorato**. Le operazioni sono puramente booleane.

| S3 S2 S1 S0 | Operazione (F) |
|-------------|----------------|
| 0 0 0 0 | NOT(A) |
| 0 0 0 1 | NOT(A OR B) |
| 0 0 1 0 | NOT(A) AND B |
| 0 0 1 1 | 0 |
| 0 1 0 0 | NOT(A AND B) |
| 0 1 0 1 | NOT(B) |
| 0 1 1 0 | A XOR B |
| 0 1 1 1 | A AND NOT(B) |
| 1 0 0 0 | NOT(A) OR B |
| 1 0 0 1 | NOT(A XOR B) |
| 1 0 1 0 | B |
| 1 0 1 1 | A AND B |
| 1 1 0 0 | 1 |
| 1 1 0 1 | A OR NOT(B) |
| 1 1 1 0 | A OR B |
| 1 1 1 1 | A |

### Modalità aritmetica (M = 0)

In questa modalità, **Cn determina se viene aggiunto un riporto iniziale**. Le operazioni includono somme, sottrazioni e incrementi/decrementi.

| S3 S2 S1 S0 | Cn = 0 → Operazione | Cn = 1 → Operazione |
|-------------|----------------------|----------------------|
| 0 0 0 0 | A + 1 | A |
| 0 0 0 1 | (A + B) + 1 | A + B |
| 0 0 1 0 | (A + NOT(B)) + 1 | A + NOT(B) |
| 0 0 1 1 | 0 | -1 |
| 0 1 0 0 | A + (A AND NOT(B)) + 1 | A + (A AND NOT(B)) |
| 0 1 0 1 | (A + B) + (A AND NOT(B)) + 1 | (A + B) + (A AND NOT(B)) |
| 0 1 1 0 | A - B | A - B - 1 |
| 0 1 1 1 | A AND NOT(B) | (A AND NOT(B)) - 1 |
| 1 0 0 0 | A + (A AND B) + 1 | A + (A AND B) |
| 1 0 0 1 | A + B + 1 | A + B |
| 1 0 1 0 | (A + NOT(B)) + (A AND B) + 1 | (A + NOT(B)) + (A AND B) |
| 1 0 1 1 | A AND B | (A AND B) - 1 |
| 1 1 0 0 | A + A + 1 | A + A |
| 1 1 0 1 | (A + B) + A + 1 | (A + B) + A |
| 1 1 1 0 | (A + NOT(B)) + A + 1 | (A + NOT(B)) + A |
| 1 1 1 1 | A | A - 1 |

> **Note**:
> - `+` indica **OR logico** in modalità logica, **somma aritmetica** in modalità aritmetica.
> - `*` o `AND` indica **AND logico**.
> - `NOT(B)` equivale a complemento a 1 di B.
> - `-1` in binario a 4 bit corrisponde a `1111`.

---

## Autore e licenza

- **Autore**: Leonardo Galli  
- **Ultimo aggiornamento**: 29 ottobre 2025  
- **Licenza**: [GNU General Public License v3.0 (GPL-3.0)](https://www.gnu.org/licenses/gpl-3.0.html)  
- **Repository ufficiale**: [https://github.com/Leo-Galli/74181](https://github.com/Leo-Galli/74181)  

Il codice è open source: è possibile usarlo, modificarlo e distribuirlo, purché le modifiche siano rese disponibili con la stessa licenza.