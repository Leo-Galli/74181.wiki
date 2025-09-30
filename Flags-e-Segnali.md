# Flag e Segnali

Questa pagina descrive i **flag** e i segnali di uscita calcolati dal **Simulatore ALU 74181**, sia nella versione 4 bit che in quella estesa a 32 bit.

---

## Flag principali

| Flag | Descrizione | Condizione di attivazione |
|------|------------|---------------------------|
| **C (Carry)** | Riporto generato dall’operazione aritmetica | Attivo se c’è un riporto dal bit più significativo |
| **V (Overflow)** | Sovraccarico in complemento a 2 | Attivo se il risultato supera il limite rappresentabile |
| **Z (Zero)** | Indica risultato nullo | Attivo se tutti i bit del risultato sono 0 |
| **N (Negative)** | Segnale di risultato negativo | Attivo se il bit più significativo (MSB) è 1 |

---

## Segnali di controllo

- **M** → modalità: seleziona aritmetica o logica  
- **S[3:0]** → selezione operazione specifica  
- **Cn** → carry in (riporto in ingresso per ALU a 4 bit o 32 bit)

> Nei blocchi concatenati della versione 32 bit, i segnali di carry e overflow vengono propagati correttamente tra tutti gli ALU a 4 bit.

---

## Esempio di calcolo dei flag

Operazione: `1010 + 0111`

| Bit Operando | Operazione | Risultato | Flag |
|--------------|------------|-----------|------|
| 1010 + 0111  | Somma      | 0001      | C=1, V=0, Z=0, N=0 |

> Carry (C) è 1 perché c’è un riporto oltre il bit più significativo.  
> Zero (Z) è 0 perché il risultato non è nullo.  
> Negative (N) è 0 perché il MSB del risultato è 0.

---

## Note

- I flag vengono aggiornati **ad ogni operazione**.  
- Tutti i flag possono essere visualizzati nei file di output del simulatore.  
- L’analisi dei flag è fondamentale per comprendere il comportamento dell’ALU in aritmetica a complemento a 2.

