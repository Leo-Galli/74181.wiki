# Gestione della Memoria

Il **Simulatore ALU 74181** utilizza una gestione della memoria semplificata per memorizzare stati, registri e risultati intermedi delle operazioni.  
Questa pagina descrive come viene implementata la gestione interna e come i dati vengono salvati su file.

---

## Struttura della memoria

- **Registri principali**
  - `REG_A` — operando A (4/32 bit)
  - `REG_B` — operando B (4/32 bit)
  - `REG_OUT` — risultato dell’operazione
  - `REG_FLAGS` — stato dei flag (C, V, Z, N)

- **Buffer temporanei**
  - utilizzati per propagare carry/overflow tra le ALU in cascata (versione 32 bit)
  - resettati a ogni ciclo di clock simulato

---

## Allocazione dinamica

- I registri e i vettori vengono allocati dinamicamente tramite `malloc()` quando richiesto.  
- Dopo l’esecuzione, la memoria viene liberata con `free()` per evitare **memory leaks**.  
- L’uso della memoria è costante e proporzionale al numero di bit simulati (4 o 32).

---

## Salvataggio su file

Il simulatore supporta I/O persistente:

- File di input (`input_alu.txt`, `input_alu32.txt`, ecc.) caricati in memoria
- Risultati scritti in:
  - `risultati_alu_74181.txt`
  - `risultati_alu32.txt`
  - `risultati_bin.txt`
  - `risultati_dec.txt`

Ogni operazione scrive:
- operandi
- risultato
- stato dei flag
- ciclo di clock simulato

---

## Gestione errori memoria

- Controllo dopo ogni `malloc()` per verificare che la memoria sia stata allocata.  
- Messaggi di errore chiari in caso di esaurimento della memoria.  
- Input non validi gestiti con reset dei registri e valori neutri.

---

## Ottimizzazioni

- Nella versione a 32 bit, i registri sono organizzati in **array di 8 ALU a 4 bit**, riducendo la complessità del codice.  
- I flag vengono calcolati in un’unica passata, evitando duplicazioni.  
- Operazioni di conversione binario ↔ decimale usano buffer temporanei riutilizzabili, minimizzando le allocazioni.
