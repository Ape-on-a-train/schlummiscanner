<p align="center"><img src="bilder/logo.png" width="140" alt="Schlummi, eine schlafende Eule mit Schlafmütze"></p>

# Schlummiscanner

Pokémon-Karten mit der Handykamera erkennen und Preise ansehen. Kostenlos, ohne Werbung und ohne Konto.

**[App herunterladen (APK)](https://github.com/Ape-on-a-train/schlummiscanner/releases/latest)** · [English](#english)

[Version 1.9.6](https://github.com/Ape-on-a-train/schlummiscanner/releases/tag/v1.9.6) ist die aktuelle Standardversion: Sammlung mit farbigen Bindern und Decks, Set-Ansicht mit Packfotos sowie korrigierte Set-Logos und -Symbole. [Version 1.9.9-beta4](https://github.com/Ape-on-a-train/schlummiscanner/releases/tag/v1.9.9-beta4) ist die aktuelle Vorabversion mit Binder-Import, wählbarem Deck-Vorschaubild und Kartentext, Sicherung im gemeinsamen Ordner, feinerer Deckanalyse, Binder-Vollbild mit Seitenwischen und Zoom sowie dem Bestätigen fehlender Binderplätze. Die Bilder zeigen noch 1.8.

<p align="center">
  <img src="bilder/scannen-de.png" width="260" alt="Scan-Ansicht">
  <img src="bilder/optionen-de.png" width="260" alt="Optionen">
</p>

## Was die App kann

- Erkennt deutsche, englische und japanische Karten an Bild, Name und Nummer
- Zeigt Preise von Cardmarket und TCGplayer, wahlweise in Euro oder US-Dollar
- Fragt nach, wenn dasselbe Bild in mehreren Sets erschienen ist
- Sortiert gescannte Karten in Ordner und schreibt dazu eine Textliste
- Verwaltet die Sammlung in farbigen Bindern, Master-Sets und Decks; Binder und Decks lassen sich als TXT oder CSV exportieren, Binder zusätzlich aus TXT-/CSV-Exporten und PTCGL-Decklisten importieren
- Markiert fehlende Plätze in Set- und Master-Bindern per Tipp als vorhanden
- Zeigt Binder als Vollbild mit 3x3-Taschen und Seitenwischen; einzelne Karten lassen sich zoomen und im Querformat lesen
- Zeigt für Decks ein wählbares Vorschaubild, Kartentexte und eine feinere Deckanalyse; eine Sicherung wird als `Schlummiscanner-Backup.json` im gemeinsamen Ordner abgelegt
- Zeigt in der Set-Ansicht Logo, Symbol und echte Booster-Packfotos
- Spielt auf Wunsch einen Ton, wenn eine Karte mehr wert ist als ein einstellbarer Betrag
- Oberfläche auf Deutsch und Englisch

## Installieren

Nötig ist ein Handy mit Android 7.0 oder neuer und 64-Bit-ARM-Prozessor.

1. Auf dem Handy die [neueste Version](https://github.com/Ape-on-a-train/schlummiscanner/releases/latest) öffnen und die Datei mit der Endung `.apk` laden.
2. Die Datei öffnen. Fragt Android nach, dem Browser das Installieren unbekannter Apps erlauben.
3. App starten und den Kamerazugriff erlauben.

Neue Versionen einfach darüber installieren, der Verlauf bleibt erhalten. Neue Karten-Sets kommen in der App über „Optionen“ und „Kartendatenbank aktualisieren“.

## Gut zu wissen

- Preise mancher japanischer Karten und Promos stammen nur vom US-Markt (TCGplayer) und werden umgerechnet.
- Preise sind Richtwerte und nicht nach Sprache oder Zustand der Karte getrennt.
- Spiegelungen und sehr unruhige Untergründe können die Erkennung stören. Ein schlichter Untergrund hilft.
- Holokarten: Blitz aus, Licht von der Seite und die Karte vor dem Scan leicht kippen. Die App rechnet wandernden Glanz heraus.
- Für einzelne Karten gibt es kein Vorschaubild.

Fehler oder Wünsche gerne [hier melden](https://github.com/Ape-on-a-train/schlummiscanner/issues).

## Datenschutz

Fotos werden auf dem Handy ausgewertet und nicht gespeichert oder hochgeladen. Für Kartendaten, Bilder, Preise und Wechselkurse fragt die App TCGdex, CardCorpus, die Pokémon TCG API, CardDex, Frankfurter und GitHub ab. Packfotos in der Set-Ansicht kommen von CardDex. Die Preise von TCGCSV kommen als Datei über GitHub. Diese Dienste sehen dabei die IP-Adresse. Die Texterkennung stammt von Google ML Kit und [kann technische Nutzungsdaten an Google senden](https://developers.google.com/ml-kit/android-data-disclosure).

## Datenquellen

Kartendaten und Preise: [TCGdex](https://tcgdex.dev/). Packfotos in der Set-Ansicht: [CardDex](https://carddex.dev/) (Data by CardDex). Preise: [Cardmarket](https://www.cardmarket.com/), [TCGplayer](https://www.tcgplayer.com/), zusätzliche Preise von TCGplayer über [TCGCSV](https://tcgcsv.com/). Weitere Karten, Bilder und japanische Namen: [CardCorpus](https://www.cardcorpus.com/) (Daten [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) und [Pokémon TCG API](https://pokemontcg.io/). Kartendatenbank: [GitHub](https://github.com/Ape-on-a-train/pokescan-daten). Wechselkurse: [Frankfurter](https://frankfurter.dev/). Texterkennung: [Google ML Kit](https://developers.google.com/ml-kit/android-data-disclosure).

## Fan-Projekt

Schlummiscanner ist ein inoffizielles, kostenloses Fan-Projekt. Es steht in keiner Verbindung zu Nintendo, The Pokémon Company, Creatures Inc. oder GAME FREAK inc. und wird von ihnen weder unterstützt noch genehmigt. Pokémon, Kartennamen und Kartenbilder gehören ihren jeweiligen Rechteinhabern. Die App ist nicht zum Verkauf bestimmt.

---

# English

Recognise Pokémon cards with your phone camera and look up prices. Free, no ads, no account.

**[Download the app (APK)](https://github.com/Ape-on-a-train/schlummiscanner/releases/latest)**

[Version 1.9.6](https://github.com/Ape-on-a-train/schlummiscanner/releases/tag/v1.9.6) is the current standard version: a collection with coloured binders and decks, a set view with pack photos, and fixed set logos and symbols. [Version 1.9.9-beta4](https://github.com/Ape-on-a-train/schlummiscanner/releases/tag/v1.9.9-beta4) is the current pre-release with binder import, chosen deck covers and card text, shared-folder backup, more detailed deck analysis, a full-screen binder with page swiping and zoom, and one-tap confirmation of missing binder slots. The screenshots still show 1.8.

<p align="center">
  <img src="bilder/scan-en.png" width="260" alt="Scan view">
  <img src="bilder/options-en.png" width="260" alt="Options">
</p>

## Features

- Recognises German, English and Japanese cards by artwork, name and number
- Shows Cardmarket and TCGplayer prices in euros or US dollars
- Asks you when the same artwork appeared in several sets
- Sorts scanned cards into folders and writes a text list
- Manages the collection in coloured binders, master sets and decks; binders and decks can be exported as TXT or CSV, and binders can also be imported from TXT and CSV exports and PTCGL deck lists
- Marks missing slots in set and master binders as present with a tap
- Shows binders full-screen with 3x3 pockets and page swiping; cards can be zoomed and read in landscape
- Offers chosen deck covers, readable card text and a more detailed deck analysis; backups are stored as `Schlummiscanner-Backup.json` in the shared folder
- Shows the set logo, symbol and real booster pack photos in the set view
- Can play a sound when a card is worth more than a limit you set
- Interface in English and German

## Install

You need Android 7.0 or later and a 64-bit ARM phone.

1. On your phone, open the [latest release](https://github.com/Ape-on-a-train/schlummiscanner/releases/latest) and download the `.apk` file.
2. Open the file. If Android asks, allow your browser to install unknown apps.
3. Start the app and allow camera access.

Install new versions over the old one to keep your history. To get new card sets, use "Options" and "Update card database" in the app.

## Good to know

- Prices of some Japanese cards and promos come from the US market only (TCGplayer).
- Prices are estimates and don't take card language or condition into account.
- Glare and very busy backgrounds can make recognition harder. A plain surface helps.
- Holo cards: turn off the flash, use light from the side and tilt the card slightly before scanning. The app removes moving glare.
- A few cards have no preview image.

Please [report problems or ideas here](https://github.com/Ape-on-a-train/schlummiscanner/issues).

## Privacy

Photos are analysed on your phone and are never stored or uploaded. The app contacts TCGdex, CardCorpus, the Pokémon TCG API, CardDex, Frankfurter and GitHub for card data, images, prices and exchange rates. Booster pack photos in the set view come from CardDex. TCGCSV prices are delivered as a file via GitHub. These services see your IP address. Text recognition uses Google ML Kit, which [may send technical usage data to Google](https://developers.google.com/ml-kit/android-data-disclosure).

## Fan project

Schlummiscanner is an unofficial, free fan project. It is not affiliated with, endorsed or approved by Nintendo, The Pokémon Company, Creatures Inc. or GAME FREAK inc. Pokémon, card names and card images belong to their respective owners. The app is not for sale.

## Credits

Card data and prices: [TCGdex](https://tcgdex.dev/). Booster pack photos in the set view: [CardDex](https://carddex.dev/) (Data by CardDex). Prices: [Cardmarket](https://www.cardmarket.com/), [TCGplayer](https://www.tcgplayer.com/), additional prices from TCGplayer via [TCGCSV](https://tcgcsv.com/). Additional cards, images and Japanese card names: [CardCorpus](https://www.cardcorpus.com/) (data [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), names merged into the card database) and [Pokémon TCG API](https://pokemontcg.io/). Card database: [GitHub](https://github.com/Ape-on-a-train/pokescan-daten). Exchange rates: [Frankfurter](https://frankfurter.dev/). Built with [OpenCV](https://opencv.org/) (Apache 2.0), [ML Kit](https://developers.google.com/ml-kit), CameraX, Jetpack Compose, OkHttp, Retrofit, Coil and [libavif](https://github.com/AOMediaCodec/libavif).
