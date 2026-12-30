![Coreshield Protection](https://coreshield.cc/img/curse/protection/01-cover.jpg)

[English](README.md) · **Italiano**

# Coreshield Protection

Tiene al sicuro una costruzione, una strada o un paese intero. Serve solo sul server: chi gioca non installa niente.

Ogni zona ha nove regole, tutte accese:

| Regola | Cosa ferma |
|---|---|
| `costruire` | Chi rompe, costruisce, versa o pianta |
| `esplosioni` | I danni delle esplosioni ai blocchi |
| `fuoco` | Il fuoco acceso dentro o che arriva da fuori |
| `liquidi` | Acqua e lava che arrivano da fuori |
| `pistoni` | I pistoni che spingono o tirano attraverso il confine |
| `creature` | Le creature che spostano o mangiano blocchi |
| `macchine` | Le macchine fuori che lavorano dentro |
| `quadri` | Quadri, cornici e portarmature toccati |
| `natura` | Sabbia che frana, foglie che cadono, piante che si allargano |

Porte, leve e casse funzionano. Ferma anche attrezzi e macchine di altre mod: guarda il blocco che sta per cambiare, non un elenco di oggetti.

## Comandi

| Comando | Cosa fa |
|---|---|
| `/protezione` | Dice se il punto dove ti trovi è protetto |
| `/protezione crea NOME RAGGIO` | Una zona tonda attorno a te, dal fondo al cielo |
| `/protezione crea NOME da X Y Z a X Y Z` | Una scatola fra due angoli |
| `/protezione libera NOME RAGGIO` | Un pezzo dentro una zona protetta dove possono costruire tutti |
| `/protezione regola ZONA REGOLA true/false` | Accende o spegne una regola |
| `/protezione amico ZONA GIOCATORE true/false` | Fa costruire un giocatore in quella zona |
| `/protezione togli ZONA` | Toglie una zona |
| `/protezione zone` | L'elenco delle zone |
| `/protezione mostra` | Il confine a puntini rossi per venti secondi |
| `/protezione lavori` | Spegne e riaccende il tuo permesso, per provare la zona come chiunque altro |
| `/protezione registro [GIOCATORE o tutto]` | Chi ha provato a rompere cosa, e dove |

Gli stessi comandi ci sono in inglese, con `/protection`. Ognuno legge i messaggi nella lingua del suo Minecraft, italiano o inglese; la console è in inglese.

## Permessi

Gli operatori possono usare tutto. Con [LuckPerms](https://luckperms.net) (facoltativo) scegli tu chi:

- `coreshield.protection.build`: costruire ovunque, vedere i confini
- `coreshield.protection.manage`: creare e cambiare le zone, leggere il registro

Le zone stanno in `config/coreshield-protection.json`, i tentativi in `logs/coreshield-protection.log`.

## Scarica

Si scarica dalla [pagina dei file](https://github.com/KerrhinDev/coreshield-protection/releases). Sono due: uno per Fabric e uno per NeoForge.

Servono:

- Minecraft 1.21.1
- Fabric (con Fabric API) o NeoForge 21.1
- Un server dedicato

## Segnalare un problema

[Apri una segnalazione](../../issues/new/choose) o scrivici su [Discord](https://discord.coreshield.cc). Se il gioco o il server si è chiuso, allega il file più recente della cartella `crash-reports`.

## Licenza

Tutti i diritti riservati. Puoi usare la mod sui server e nei pacchetti, citandola e mettendo il link alla sua pagina. Leggi [LICENSE](LICENSE). Qui ci sono i file, le novità e le segnalazioni, non il codice sorgente.

Codice e immagini sono fatti con l’aiuto dell’intelligenza artificiale e provati nel gioco.
