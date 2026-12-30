# PONG

[English](README.md) | **Italiano**

## Informazioni su questo repository

Questo repository è un fork di [flightcrank/pong](https://github.com/flightcrank/pong), un gioco di Pong scritto in C con la libreria SDL da flightcrank (2012, portato a SDL 2 nel 2019). Il repository non ha un file di licenza. Rispetto all'originale, questo fork (2023) aggiunge un progetto di Visual Studio 2022 e l'audio con SDL2_mixer, rinomina il sorgente da `pong.c` a `main.c` e sposta le bitmap in `img`.

<table>
<tr>
<td align="center"><img src="images/pong-title.png" width="400" alt="Schermata del titolo: la scritta Pong e la riga press space to begin"><br>Schermata del titolo</td>
<td align="center"><img src="images/pong-gameplay.png" width="400" alt="Una partita: le due racchette, la pallina, la linea centrale tratteggiata e il punteggio 1 a 0"><br>Una partita in corso</td>
</tr>
</table>

*Schermate riprese il 30 dicembre 2026 dalla finestra del `Pong.exe` compilato da questo repository.*

| File o cartella | Contenuto |
| --- | --- |
| `main.c` | Tutto il gioco, 907 righe. Apre una finestra di 640×480; il giocatore muove la racchetta di destra, il computer quella di sinistra, e vince chi arriva per primo a 10 punti. Schermata del titolo, punteggio e schermata di game over sono disegnati a partire dalle bitmap. |
| `img` | `title.bmp`, `numbermap.bmp` (le cifre del punteggio) e `gameover.bmp`. |
| `sound` | 5 file `.wav`: la musica, riprodotta a ciclo continuo, e i suoni per il colpo della pallina, il punto e il game over. `711657__discofield__stone-crash.wav` non viene caricato dal codice. |
| `images` | Le due schermate mostrate qui sopra. |
| `Pong.sln`, `Pong.vcxproj` | Progetto di Visual Studio (strumenti v143). La configurazione Debug x64 cerca SDL2 2.28.5 e SDL2_mixer 2.6.3 in `C:\SDL` e collega `SDL2.lib`, `SDL2main.lib` e `SDL2_mixer.lib`; le altre configurazioni non hanno impostazioni per SDL. |

Il comando `gcc pong.c ...` del README originale usa il nome del file precedente alla ridenominazione: il sorgente ora è `main.c` e richiede anche SDL2_mixer.

**Modifica in questo fork, 29 dicembre 2026.** `main.c` ora include `<string.h>`, necessario per `strcmp`. Lo stesso giorno `Pong.sln` è stato compilato così com'è (Debug x64) in una copia del repository, con MSBuild di Visual Studio 2026 (strumenti v143, MSVC 14.44) e i pacchetti di sviluppo ufficiali di SDL2 2.28.5 e SDL2_mixer 2.6.3 installati in `C:\SDL`: `main.c` si compila senza avvisi e `Pong.exe` si collega senza errori. Le altre tre configurazioni, che non hanno impostazioni per SDL, non sono state compilate.

**Prova di esecuzione, 30 dicembre 2026.** Il `Pong.exe` compilato il giorno prima è stato avviato da una cartella con l'eseguibile, le cartelle `img` e `sound` e le DLL x64 `SDL2.dll` e `SDL2_mixer.dll` delle versioni indicate sopra. Compare la schermata del titolo, la barra spaziatrice avvia la partita, la pallina si muove e il punteggio viene contato: le due schermate qui sopra vengono da quella esecuzione. L'audio non è stato verificato (SDL è stato avviato con il driver audio fittizio) e la partita non è stata giocata fino alla schermata di game over.

Il README originale, in inglese, con i comandi di gioco e le immagini, è in [README.md](README.md).
