# Kode beskrivelse

## Struktur
* Funktioner
* Variabler
* Data

## Flowcharts
Du kan finde mit kode design her under [FlowChart til kode design](https://www.figma.com/board/LlJWu2fRGwEU6n1LFTXmdn/ToDoApp?node-id=0-1&p=f&t=fAJLy051BaphA2Qv-0)


* function ppLoading(name):
*     data = hentFraLocalStorage(name)
*     evaluateData(data)

* function evaluateData(data, type):
*     if data er gyldigt:
*         if type == "homepage":
*             loadHomepage(data)
*         else if type == "darklight":
*             loadDarkLight(data)
*         else:
*             loadSide(data)
*     else:
*         if type == "homepage":
*             visTomSide("Lav ny liste")
*         else if type == "darklight":
*             opretStandardTema()
*         else:
*             visTomSide()

* function loadHomepage(data):
*     for hver liste i data:
*         lavListeSide(liste)
*     hvis ingen data:
*         lavNyListeSide()

* function addListe():
*     data = hentFraLocalStorage("liste")
*     evaluateData(data, "liste")

* function settings():
*     data = hentFraLocalStorage("settings")
*     evaluateData(data, "settings")

* function darklightMode():
*     data = hentFraLocalStorage("darklight")
*     evaluateData(data, "darklight")




