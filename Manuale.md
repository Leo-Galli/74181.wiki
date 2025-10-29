# Manuale Utente – Simulatore ALU 74181

## Introduzione

Questo programma simula il funzionamento del chip **ALU 74181**, una delle prime unità aritmetiche e logiche integrate, sviluppata da Texas Instruments negli anni '70. Il simulatore è pensato per uso didattico, sperimentale e di retrocomputing, e permette di eseguire operazioni logiche e aritmetiche a 4 bit e a 32 bit, convertire tra sistemi numerici, eseguire calcoli algebrici e analizzare il comportamento temporale del sistema in base al clock del processore host.

---

## Avvio del programma

1. Apri il terminale del tuo ambiente di sviluppo (es. GitHub Codespaces).
2. Compila il codice sorgente con il comando:
   ```bash
   gcc main.c -o simulatore
   ```
3. Avvia il programma con:
   ```bash
   ./simulatore
   ```

---

## Menu principale

All’avvio viene mostrato il seguente menu:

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

Per selezionare un’opzione, digita il numero corrispondente e premi Invio.

---

## Descrizione delle opzioni

### 1. Operazioni Logiche (ALU 74181 - Singolo)

Simula un singolo chip ALU 74181 a 4 bit. Richiede l’inserimento manuale o da file dei seguenti dati:
- Cn (carry-in)
- M (modalità: 0 = aritmetica, 1 = logica)
- A0–A3, B0–B3 (operandi)
- S0–S3 (segnali di funzione)

Mostra in output:
- F0–F3 (risultato)
- Flag A = B
- Segnali P (Propagate), G (Generate)
- Cn+4 (carry-out)

Salva il risultato in memoria e nel file `risultati_alu_74181.txt`.

---

### 2. Operazioni Logiche (ALU 74181 - Singolo con clock)

Identica all’opzione 1, ma introduce un ritardo di 2 secondi simulato in base alla frequenza del processore host.

---

### 3. Operazioni Algebriche

Offre una calcolatrice avanzata con cinque modalità:
1. **Somma sequenziale**: inserisci numeri fino a una lettera.
2. **Sottrazione sequenziale**: il primo numero è il minuendo.
3. **Moltiplicazione sequenziale**
4. **Divisione sequenziale** (con controllo divisione per zero)
5. **Espressione matematica**: es. `(10 + 5) * 2`

I risultati vengono salvati in `risultato_operazione.txt` e in memoria.

---

### 4. Convertitore Binario → Decimale

Converte una stringa binaria (es. `1101`) in decimale (`13`).  
Supporta input manuale o da file (`input_bin.txt`).  
Output salvato in `risultati_dec.txt`.

---

### 5. Convertitore Decimale → Binario

Converte un numero decimale non negativo (es. `25`) in binario (`11001`).  
Supporta input manuale o da file (`input_dec.txt`).  
Output salvato in `risultati_bin.txt`.

---

### 6. ALU in Modalità PIPO (32 bit - 8x74181)

Simula una catena di 8 chip 74181 per operazioni a 32 bit.  
Richiede:
- Due operandi decimali a 32 bit
- Segnali di controllo Cn, M, S0–S3

Il risultato viene caricato in registri PIPO (Parallel-In Parallel-Out) e mostrato a schermo.  
Salvato in `risultati_alu32.txt` e in memoria.

---

### 7. ALU in Modalità PIPO (32 bit - 8x74181 con clock)

Identica all’opzione 6, con un ritardo di 2 secondi basato sul clock del processore.

---

### 8. Visualizza Memoria

Mostra lo storico dei risultati salvati in memoria dinamica, con:
- Contenuto di ogni cella
- Stato della memoria (capacità allocata e celle occupate)

---

### 9. Calcolo del Clock

1. Rileva automaticamente il modello del processore host.
2. Cerca la frequenza nel database interno.
3. Calcola la durata di un ciclo di clock in nanosecondi.
4. Simula 1000 cicli di clock.

Supporta Linux, Windows e macOS.

---

### 0. Esci

Termina il programma, libera la memoria allocata e mostra un messaggio di conferma.

---

## Input da file

Le funzioni principali supportano l’input da file:

| Funzione | File di input | Formato esempio |
|----------|---------------|------------------|
| ALU 4-bit | `input_alu.txt` | `Cn: <0>`<br>`M: <1>`<br>`A0: <1>` ... |
| ALU 32-bit | `input_alu32.txt` | `Operando A: <255>`<br>`Cn: <0>` ... |
| Bin → Dec | `input_bin.txt` | `Numero Binario: <1101>` |
| Dec → Bin | `input_dec.txt` | `Numero Decimale: <13>` |

Se il file non esiste, viene creato automaticamente con valori di esempio.

---

## Salvataggio dei risultati

Tutti i risultati delle operazioni vengono salvati nei seguenti file:
- `risultati_alu_74181.txt`
- `risultati_alu32.txt`
- `risultati_dec.txt`
- `risultati_bin.txt`
- `risultato_operazione.txt`

Inoltre, ogni risultato viene memorizzato in un buffer dinamico accessibile tramite l’opzione 8.

---

## Compatibilità

Il programma è compatibile con:
- **Windows** (7 o superiore)
- **Linux** (qualsiasi distribuzione)
- **macOS**

Non richiede librerie esterne. È sufficiente un compilatore C standard (GCC, Clang, MinGW).

---

## Riferimento operazioni ALU 74181

La tabella seguente mostra le operazioni eseguite in base ai segnali di controllo.

### Modalità logica (M = 1)

| S3 S2 S1 S0 | Operazione |
|-------------|------------|
| 0 0 0 0 | F = NOT(A) |
| 0 0 0 1 | F = NOT(A + B) |
| 0 0 1 0 | F = NOT(A) * B |
| 0 0 1 1 | F = 0 |
| 0 1 0 0 | F = NOT(A * B) |
| 0 1 0 1 | F = NOT(B) |
| 0 1 1 0 | F = A XOR B |
| 0 1 1 1 | F = A * NOT(B) |
| 1 0 0 0 | F = NOT(A) + B |
| 1 0 0 1 | F = NOT(A XOR B) |
| 1 0 1 0 | F = B |
| 1 0 1 1 | F = A * B |
| 1 1 0 0 | F = 1 |
| 1 1 0 1 | F = A + NOT(B) |
| 1 1 1 0 | F = A + B |
| 1 1 1 1 | F = A |

### Modalità aritmetica (M = 0)

| S3 S2 S1 S0 | Cn=0 → Operazione | Cn=1 → Operazione |
|-------------|-------------------|-------------------|
| 0 0 0 0 | A + 1 | A |
| 0 0 0 1 | (A + B) + 1 | A + B |
| 0 0 1 0 | (A + NOT(B)) + 1 | A + NOT(B) |
| 0 0 1 1 | 0 | -1 |
| 0 1 0 0 | A + (A * NOT(B)) + 1 | A + (A * NOT(B)) |
| 0 1 0 1 | (A + B) + (A * NOT(B)) + 1 | (A + B) + (A * NOT(B)) |
| 0 1 1 0 | A - B | A - B - 1 |
| 0 1 1 1 | A * NOT(B) | A * NOT(B) - 1 |
| 1 0 0 0 | A + (A * B) + 1 | A + (A * B) |
| 1 0 0 1 | A + B + 1 | A + B |
| 1 0 1 0 | (A + NOT(B)) + (A * B) + 1 | (A + NOT(B)) + (A * B) |
| 1 0 1 1 | A * B | A * B - 1 |
| 1 1 0 0 | A + A + 1 | A + A |
| 1 1 0 1 | (A + B) + A + 1 | (A + B) + A |
| 1 1 1 0 | (A + NOT(B)) + A + 1 | (A + NOT(B)) + A |
| 1 1 1 1 | A | A - 1 |

> Nota: “X” indica valore indifferente.  
> Nella tabella, `+` rappresenta OR logico o somma aritmetica a seconda del contesto, `*` è AND logico, `XOR` è esclusivo OR, `PLUS` e `MINUS` indicano operazioni aritmetiche.

---

## Autore e licenza

- **Autore**: Leonardo Galli  
- **Ultimo aggiornamento**: 29 ottobre 2025  
- **Licenza**: GPL-3.0  
- **Repository**: [https://github.com/Leo-Galli/74181](https://github.com/Leo-Galli/74181)