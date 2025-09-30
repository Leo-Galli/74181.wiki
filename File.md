# Struttura File

Questa pagina descrive i file di input e output del **Simulatore ALU 74181**, sia per la versione 4 bit che per la versione estesa a 32 bit.

---

## File di Input

| File | Scopo | Formato |
|------|-------|--------|
| `input_alu.txt` | Operazioni ALU 4 bit | Esempio: `1010 + 0011` |
| `input_alu32.txt` | Operazioni ALU 32 bit | Esempio: `00000001_00000010 + 00000011_00000100` |
| `input_bin.txt` | Conversione Binario → Decimale | Esempio: `1010` |
| `input_dec.txt` | Conversione Decimale → Binario | Esempio: `10` |

> I file possono essere creati manualmente o generati automaticamente dal simulatore se non presenti.

---

## File di Output

| File | Contenuto |
|------|-----------|
| `risultati_alu_74181.txt` | Risultati operazioni 4 bit con flag (C, V, Z, N) |
| `risultati_alu32.txt` | Risultati operazioni 32 bit con flag propagati |
| `risultati_bin.txt` | Conversioni da binario a decimale |
| `risultati_dec.txt` | Conversioni da decimale a binario |

---

## Formato risultati

- Risultati aritmetici/logici: `<operazione> = <risultato> | C=<carry> V=<overflow> Z=<zero> N=<negative>`
- Esempio:  
```

1010 + 0011 = 1101 | C=0 V=0 Z=0 N=0

```

---

## Note

- I file di output vengono **sovrascritti** ad ogni esecuzione del simulatore.  
- Per batch di operazioni lunghe si consiglia di utilizzare i file di input.  
- Tutti i file devono essere in **ASCII/UTF-8** per corretto parsing.  
