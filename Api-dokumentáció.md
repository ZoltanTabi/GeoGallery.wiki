# Components
## FullImageScreen
### Konstansok
* dispatch - aszinkron függvényhívásokhoz szükséges konstans
* navigation - navigációhoz szükséges konstans
* route - adott oldalhoz tartozó paraméterekt tartalmazó konstans
* windowWidth - adott hardver képernyőjének szélessége
* windowHeight - adott hardver képernyőjének magassága
* actLabels - minden olyan címke azonosítóját tartalmazó lista, amely az adott megnyitott képhez van rendelve
* otherLabels - minden olyan címke azonosítóját tartalmazó lista, amely nincs hozzárendelve az adott képhez
* photoDate - az adott kép létrehozásának dátuma, vagy ennek hiányában a "No date information" szöveg
* photoCountry - értéke, hogy az adott kép melyik országban készült, vagy ennek az információnak hiányában "No country information" szöveg
* photoCity - értéke, hogy az adott kép melyik városban készült, vagy ennek az információnak hiányában "No city information" szöveg
### Állapotok
* photoState - referencia a store-ban tárolt képekre
* labelState - referencia a store-ban tárolt címkékre
* photoObject - aktuálisan megjelenített képet tartalmazó állapot
* open - az odalon lévő FAB gomb nyitott-zárt állapota
* visibleInfo - az adott kép információs felugró ablakának látható-nem látható állapota
* visibleDelete - az adott kép törlésének jóváhagyás felugró ablakának látható-nem látható állapota
* visibleLabel - az adott képhez tartozó címkék megtekintés és módosítás felugró ablakának látható-nem látható állapota
### Funkciók
* onLabelEditing(propLabel) - a propLabel változóban megkapott címke azonosítót paraméterül átadva átnavigál a címke szerkesztő oldalra
* onStateChange() - megváltoztatja a FAB gombhoz tartozó állapot értékét
* showInfo(), hideInfo() - az információs ablakhoz tartozó állapot értékét változtatják
* showDelete(), hideDelete() - a törlés jóváhagyás ablakhoz tartozó állapot értékét változtatják
* showLabel(), hideLabel() - a címkék ablakhoz tartozó állapot értékét változtatják
* onDelete() - törli az adott képet a store-ból és visszalép az előző oldalra
## GalleryScreen
## ImageList
## LabelEditingScreen
## MapScreen
# Enums
## clusterType
## drawingMode
## mapStyle
## screen
## stateEnum
# Helpers
## drawing
## exifDataReader
## functions
## searchFilter
# Interfaces
## label
## photo
## searchTerm
# Storage
## asyncStorage
## index
## store
# Storage - actions
## comonAction
## labelAction
## photoAction
## searchTermAction
# Storage - reducers
## labelReducer
## photoReducer
## searchTermReducer
# App