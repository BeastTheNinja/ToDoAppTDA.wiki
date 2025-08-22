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

* // ✅ Opgave afkrydsning
* function toggleTaskComplete(taskId):
*     find task i data
*     skift status "completed" ↔ "not completed"
*     gem i localStorage
*     opdater visning

* // ✏️ Rediger titel
* function editTitle(itemId):
*     aktiver inputfelt for titel
*     når bruger gemmer:
*         opdater data
*         gem i localStorage
*         opdater visning

* // 🗑️ Delete (med prompt)
* function deleteItem(itemId):
*     visModal("Er du sikker? [Ja / Nej]")
*     hvis Ja:
*         fjern item fra data
*         gem i localStorage
*         opdater visning
*     hvis Nej:
*         luk modal

* // 🏠 Homepage knap
* function goHomepage():
*     handleButton("homepage", "homepageData")


* // Knapper:
* knap "Tilføj liste" → handleButton("liste", "listeData")
* knap "Indstillinger" → handleButton("settings", "settingsData")
* knap "Dark/Light mode" → handleButton("darklight", "themeData")
* knap "Homepage" → goHomepage()

* Ikoner på opgaver:
* - ✅ check → toggleTaskComplete(taskId)
* - ✏️ blyant → editTitle(itemId)
* - 🗑️ skraldespand → deleteItem(itemId)
