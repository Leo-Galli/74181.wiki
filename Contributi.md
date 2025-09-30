# Licenza e Contributi

Questa pagina raccoglie le informazioni sulla **licenza** del progetto e su come contribuire allo sviluppo del **Simulatore ALU 74181**.

---

## Licenza

Il progetto è distribuito sotto licenza **GNU GPL 3.0**.  
Questo significa che:

- Il codice è libero e modificabile.  
- Ogni distribuzione o modifica deve mantenere la stessa licenza.  
- È richiesto il riconoscimento dell’autore originale.  

📄 Per maggiori dettagli: [Testo ufficiale GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html)  

---

## Come contribuire

1. **Fork** del repository  
2. **Clona** il fork in locale  
   ```bash
   git clone https://github.com/Leo-Galli/74181.git
   cd 74181

   ```
3. **Crea un branch** per le modifiche

   ```bash
   git checkout -b feature-nome-feature
   ```
4. **Implementa e testa** la modifica
5. **Commit** chiaro e descrittivo

   ```bash
   git commit -m "Aggiunta funzione XYZ"
   ```
6. **Push** sul tuo fork

   ```bash
   git push origin feature-nome-feature
   ```
7. **Apri una Pull Request** verso `main`

---

## Linee guida

* Codice in **C standard (C99)**
* Struttura coerente con `src/`
* Ogni nuova funzionalità deve includere un test
* Titoli e descrizioni delle PR devono essere chiari
* Commenti solo se strettamente necessari

---

## Segnalazione bug

* Aprire una **Issue** su GitHub includendo:

  * descrizione del problema
  * passaggi per riprodurlo
  * output ottenuto vs output atteso
  * informazioni su sistema operativo e compilatore

📄 È possibile anche documentare bug nel file [bugs.txt](https://github.com/Leo-Galli/74181/blob/main/bugs.txt).

---

## Contributors

<a href="https://github.com/Leo-Galli/74181/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Leo-Galli/74181" />
</a>
