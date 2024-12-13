# Wie wir mit Bootstrap arbeiten

Es existiert eine Bootstrap Komponente in unserem Projekt unter 'src/components/BootstrapTemplate.vue'. Dies enthält die grobe Struktur der Seite, dargestellt mit Kästen.

Zum Arbeiten wollen wir diese Kästen verwenden damit wir schon eine mobile Aufbereitung haben und einen immer gleichen Abstand zu den Seiten.

## Das ideale Vorgehen
Dazu geht ihr einfach in die Komponente BootstrapTemplate.vue und sucht euch eure Stelle aus. 
Beispiel: 

Jemand möchte das Kontaktformular bauen, sucht sich den Part in der vue mit Kontaktformular raus, hier:

```
<div class="row g-3 mb-4">
    <div class="col-12 bg-dark text-white text-center p-3">
      Kontaktformular (100%)
    </div>
</div>
```

der Part wird rauskopiert und bildet den "Umrand" eurer Programmierung. Der Teil nach dem col-xx kann rausgelöscht werden nach dem Kopieren, sonst habt ihr ggf. ungewollte Stylings.

Das Gridsystem in Grid funktionert nämlich auf folgende Weise:

```
<div class="container">
  <div class="row">
    <div class="col">
      Column
    </div>
    <div class="col">
      Column
    </div>
    <div class="col">
      Column
    </div>
  </div>
</div>
```

Es gibt einen container der drumherum liegt, dann die Row, also die Reihe und die col, also die Colums, es ist etwas als Tabelle vorstellbar. 
Es ist ein 12-Grid System, um also gewisse Spalten, also Columns anzulegen wird col-1, col-2, col-3 etc. verwendet. 

Wenn ihr zwei gleich große Spalten wollt setzt ihr col-6 und col-6, weil 6 + 6 = 12 ergeben und so die 100% und so müsst ihr das weiter denken, zum Beispiel für drei gleich große Spalten rechnet ihr 12 : 3 also 4, dementsprechend wird col-4, col-4, col-4 gesetzt. 

![image](https://github.com/user-attachments/assets/70d15a69-46d9-4bf8-af33-0c721692a705)

_Achtung: auch wenn ihr nur eine Spalte habt (also 100%), setzt ihr bitte trotzdem col-12, je nachdem ob ihr Anpassungen auf der mobilen Seite habt oder nicht

Der container muss nicht nochmal gesetzt werden, was benötigt wird sind die row mit den cols. Das ist deshalb so weil wir bereits einen container in der App.vue haben:

```
<main class="container mt-5 px-5 px-lg-5 px-md-4">
<!--    Hier kommen eure Componenten rein, außer der Footer und Header-->
    <BootstrapTemplate />
    <TextAndImageTemplate />
</main>
```

Hinter diesen "Abkürzungen" steckt übrigens eine Menge CSS. Eine row setzt zum Beispiel (plus weitere schöne Sachen):

```
display: flex;
flex-wrap: wrap;
```

Ausgeschlossen ist hier später der Header und der Hintergrund da diese aus dem Muster ausbrichen und seperat angelegt werden muss.

Wichtig für Bootstrap ist:

Wir verwenden möglichst wenig eigenes CSS, aber natürlich wird es verwendet. Bootstrap hat selbst aber viele Möglichkeiten. Achtet bitte darauf das wenn ihr nach bestimmten Sachen schaut das ihr die richtige Dokumentation von v.5 verwendet da wir 5.3 haben. Hier einmal zu finden:
https://getbootstrap.com/docs/5.0/layout/grid/

## Die (media-)Breakpoints

Bootstrap hat praktischerweise schon eigene Breakpoints festgelegt
Diese findet ihr unter
\node_modules\bootstrap\scss\_variables.scss

Sie sehen folgendermaßen aus:

```
$grid-breakpoints: (
  xs: 0,
  sm: 576px,
  md: 768px,
  lg: 992px,
  xl: 1200px,
  xxl: 1400px
) !default;
```

Das zeichnet sich folgendermaßen ab, als Beispiel:

Ihr habt eine div mit dem col-12, jetzt wollt ihr das jenes aber ab einer gewissen Größe nur noch halb so groß ist, also setzt ihr col-md-6.

Das bedeutet übersetzt: Bitte setze die col ab der Größe md (siehe oben also 768px) auf 6 (50%, bzw. Hälfte von 12)
Damit alles aber auch noch richtig stimmt wenn es kleiner als md (768px) ist bleibt col-12 enthalten, euer div sieht also folgendermaßen aus:

`<div class="col-md-6 col-12">`
So ist das Element ab md (768px) nur noch halb so groß und wenn es kleiner ist steht es auf 100%
