
# Utilizzo del Simulatore

Questa pagina descrive come utilizzare il **Simulatore ALU 74181**, sia in modalità interattiva sia tramite file di input.

---

## Avvio

Eseguire il simulatore dalla cartella principale della repository:

```bash
./simulatore_74181
````

Su Windows:

```bash
simulatore_74181.exe
```

---

## Modalità di utilizzo

### 1. Interattiva

* Inserire le operazioni direttamente nel terminale.
* Formato operazioni 4 bit:

  * Logiche: `1010 AND 0101`
  * Aritmetiche: `1100 + 0011`
* Il simulatore restituisce:

  * Risultato binario
  * Flag: Carry, Overflow, Zero, Negative

### 2. Tramite file di input

* Creare un file di testo con le operazioni desiderate.
* File supportati:

  * `input_alu.txt` → operazioni 4 bit
  * `input_alu32.txt` → operazioni 32 bit
  * `input_bin.txt` → binario → decimale
  * `input_dec.txt` → decimale → binario
* Il simulatore legge automaticamente i file e scrive l’output in:

  * `risultati_alu_74181.txt`
  * `risultati_alu32.txt`
  * `risultati_bin.txt`
  * `risultati_dec.txt`

---

## Esempio pratico

**Input (`input_alu.txt`):**

```
1010 + 0011
1100 AND 0110
0111 XOR 0101
```

**Output (`risultati_alu_74181.txt`):**

```
1010 + 0011 = 1101 | C=0 V=0 Z=0 N=0
1100 AND 0110 = 0100 | C=0 V=0 Z=0 N=0
0111 XOR 0101 = 0010 | C=0 V=0 Z=0 N=0
```

---

## Note

* I flag vengono aggiornati ad ogni operazione.
* In modalità 32 bit, le operazioni vengono propagate tra ALU concatenati.
* Tutti i file vengono creati automaticamente se non presenti.
* Per simulazioni complesse, si consiglia di utilizzare la modalità file per batch di operazioni.

