
> Åpne denne siden på [https://oysa88.github.io/oled-skjerm/](https://oysa88.github.io/oled-skjerm/)

## Bruk som utvidelse

Dette kodeområdet kan bli lagt til som en **utvidelse** i MakeCode.

* åpne [https://makecode.microbit.org/](https://makecode.microbit.org/)
* klikk på **Nytt prosjekt**
* klikk på **Utvidelser** i menyen under tannhjulet
* søk etter **https://github.com/oysa88/oled-skjerm** og importér

## Rediger dette prosjektet

For å redigere dette kodeområdet i MakeCode.

* åpne [https://makecode.microbit.org/](https://makecode.microbit.org/)
* klikk på **Importer** og så på **Importér URL**
* lim inn **https://github.com/oysa88/oled-skjerm** og klikk på importér

#### Metadata (brukes for søk, visualisering)

* for PXT/microbit
<script src="https://makecode.com/gh-pages-embed.js"></script><script>makeCodeRender("{{ site.makecode.home_url }}", "{{ site.github.owner_name }}/{{ site.github.repository_name }}");</script>


## SSD1306 og SH1106

Biblioteket støtter nå 128×64 I²C OLED med SSD1306 eller SH1106.
SSD1306 er standard, så eksisterende prosjekter og Kitronik-skjermer kan brukes uten ny oppstartskode.
Skjermtypen velges manuelt; I²C-adressen alene kan ikke identifisere kontrolleren.

For SH1106: legg blokken **velg skjermkontroller SH1106** først i **ved start**, før alle andre OLED-blokker:

```typescript
kitronik_VIEW128x64.setController(kitronik_VIEW128x64.DisplayController.SH1106)
kitronik_VIEW128x64.controlDisplayOnOff(kitronik_VIEW128x64.onOff(true))
kitronik_VIEW128x64.setFontSize(kitronik_VIEW128x64.FontSelection.Normal)
kitronik_VIEW128x64.show("ÆØÅ æøå", 1, kitronik_VIEW128x64.ShowAlign.Centre)
```

For SSD1306, utelat setController eller velg `DisplayController.SSD1306`.
Når skjermtypen endres, initialiseres og tømmes skjermen ved neste skjermkommando.
Valget gjelder bibliotekets skjermkontroller globalt; dette er ikke separat oppsett av to ulike skjermtyper samtidig.
Alle eksisterende tekststørrelser, grafikk og norske bokstaver er beholdt.

SH1106 har 132 kolonner i skjermminnet; et vanlig 128×64-modul viser 128 kolonner med forskyvning 2.
Hvis bildet ligger forskjøvet på akkurat ditt modul, utvid blokken og juster kolonneforskyvning (0–4).
Tilsvarende JavaScript: `setController(DisplayController.SH1106, 2)` i navnerommet `kitronik_VIEW128x64`.

Standard I²C-adresse er fortsatt **0x3C**, og koblingen er VCC → 3V, GND → GND, SCL → P19 og SDA → P20 på micro:bit.
Dette gjelder moduler som er spesifisert for 3 V strøm og logikk. Kontroller merkingen på modulen.
Moduler på 0x3D krever egen adressetilpasning; denne endringen legger ikke til automatisk adressesøk.

### Verifikasjon

Programtesten kontrollerer byteoverføring og koordinater for begge kontrollere, alle åtte sider,
kolonneforskyvning, direkte pikseloperasjoner, tømming, tekst/grafikk og tilbakebytte til SSD1306.
Dette erstatter ikke en fysisk test av en SH1106-skjerm eller en kompilering i MakeCode.

Referanser: [SH1106 datablad](https://files.waveshare.com/upload/0/08/SH1106_V2.3.pdf),
[Adafruit SH1106-initialisering](https://github.com/adafruit/Adafruit_SH110x/blob/master/Adafruit_SH1106G.cpp).



> Åpne denne siden på [https://oysa88.github.io/oled-skjerm-sddsh/](https://oysa88.github.io/oled-skjerm-sddsh/)

## Bruk som utvidelse

Dette kodeområdet kan bli lagt til som en **utvidelse** i MakeCode.

* åpne [https://makecode.microbit.org/](https://makecode.microbit.org/)
* klikk på **Nytt prosjekt**
* klikk på **Utvidelser** i menyen under tannhjulet
* søk etter **https://github.com/oysa88/oled-skjerm-sddsh** og importér

## Rediger dette prosjektet

For å redigere dette kodeområdet i MakeCode.

* åpne [https://makecode.microbit.org/](https://makecode.microbit.org/)
* klikk på **Importer** og så på **Importér URL**
* lim inn **https://github.com/oysa88/oled-skjerm-sddsh** og klikk på importér

#### Metadata (brukes for søk, visualisering)

* for PXT/microbit
<script src="https://makecode.com/gh-pages-embed.js"></script><script>makeCodeRender("{{ site.makecode.home_url }}", "{{ site.github.owner_name }}/{{ site.github.repository_name }}");</script>
