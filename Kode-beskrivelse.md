# Kode beskrivelse

## Struktur
* Funktioner
* Variabler
* Data

## Flowcharts
Du kan finde mit kode design her under [FlowChart til kode design](https://www.figma.com/board/LlJWu2fRGwEU6n1LFTXmdn/ToDoApp?node-id=0-1&p=f&t=fAJLy051BaphA2Qv-0)

* start App

* function ppLoading():
*     visLoadingScreen()
*     data = hentFraLocalStorage("homepageData")
*     evaluateData(data, "homepage")

* function handleButton(type, key):
*     data = hentFraLocalStorage(key)
*     evaluateData(data, type)

* function evaluateData(data, type):
*     hvis data er gyldigt:
*         hvis type == "homepage":
*             loadHomepage(data)
*         hvis type == "darklight":
*             loadDarkLight(data)
*         hvis type == "liste":
*             loadListe(data)
*         hvis type == "settings":
*             loadSettings(data)
*     ellers:
*         hvis type == "homepage":
*             visTomSide("Lav ny liste")
*         hvis type == "darklight":
*             opretStandardTema()
*         ellers:
*             visTomSide()

* function loadHomepage(data):
*     skjulLoadingScreen()
*     for hver liste i data:
*         lavListeSide(liste)
*     hvis ingen data:
*         lavNyListeSide()

* knap "Tilføj liste" → handleButton("liste", "listeData")
* knap "Indstillinger" → handleButton("settings", "settingsData")
* knap "Dark/Light mode" → handleButton("darklight", "themeData")
