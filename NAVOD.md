# Jak upravovat web

Celý web se upravuje přímo tady na GitHubu, v prohlížeči. Nic nemusíte instalovat.

Každá stránka webu je jeden soubor ve složce [`content`](content/). Po uložení změny se web sám přegeneruje a zhruba do dvou minut je změna vidět na adrese autoskola-d.cz.

## Úprava souboru krok za krokem

1. Otevřete složku [`content`](content/) a klikněte na soubor, který chcete změnit.
2. Vpravo nahoře klikněte na ikonu **tužky** (Edit this file).
3. Upravte text. Záložka **Preview** ukáže, jak bude text vypadat.
4. Klikněte na zelené tlačítko **Commit changes…** a v okně ještě jednou na **Commit changes**. Do pole se zprávou můžete krátce napsat, co jste změnili, třeba „nové ceny 2027“.

Hotovo. Kdyby se něco pokazilo, každá předchozí verze je uložená a dá se vrátit.

## Úvodní stránka

Úvodní stránka se skládá ze tří částí. Každá se upravuje v jiném souboru:

| Část úvodní stránky | Soubor |
|---|---|
| Nadpis a úvodní text nahoře | `content/_index.md` |
| Tři sloupce se službami | `content/kurz-b.md`, `content/kondicni-jizdy.md`, `content/vraceni-ridicaku.md` |
| Adresa a kontakt dole (a v patičce) | `content/kontakt.md` |

### Text ve sloupci se službou

Každá služba má jednu stránku. Na úvodní stránce se ve sloupci zobrazí jen **začátek stránky až po značku `<!--more-->`**. Pod značkou je podrobný text, který uvidí ten, kdo klikne na „Podrobnosti“.

```
---
title: "Kondiční jízdy"
uvod: 2
---

Tento krátký text se ukáže ve sloupci na úvodní stránce.

<!--more-->

Tento delší text je jen na stránce Kondiční jízdy.
```

- `title` je nadpis sloupce i stránky.
- `uvod` je pořadí sloupce na úvodní stránce (1 = vlevo). Stránka bez řádku `uvod` se na úvodní stránce nezobrazí.
- Horní část mezi čarami `---` neměňte kromě textu v uvozovkách a čísla.

### Adresa

Adresa a kontakt na úvodní stránce i v patičce se berou z horní části souboru `content/kontakt.md`, tedy z textu nad značkou `<!--more-->`. Stačí ji změnit na jednom místě.

## Jak se píše text

| Napíšete | Uvidíte |
|---|---|
| `**tučně**` | **tučně** |
| `## Nadpis` | mezititulek |
| `- položka` | odrážka |
| `[ceníku](/cenik/)` | odkaz na stránku Ceník |
| `**[Přihlásit se](/prihlaska/)**` | zelené tlačítko |
| prázdný řádek | nový odstavec |
| dvě mezery na konci řádku | nový řádek ve stejném odstavci |

Tabulky (např. v ceníku) se píšou se svislými čarami. Stačí přepsat text nebo číslo mezi čarami a čáry ponechat:

```
| Kurz | Cena |
|---|---:|
| Individuální kurz | 29 000 Kč |
```

## Obrázky a dokumenty

Soubor nahrajete do složky `static/img` (obrázky) nebo `static/dokumenty` (PDF) přes tlačítko **Add file → Upload files**. V textu na něj pak odkážete takto:

```
![Popis obrázku](/img/nazev-souboru.jpg)
[Formulář ke stažení](/dokumenty/nazev-souboru.pdf)
```

Fotky z mobilu před nahráním zmenšete, stačí šířka kolem 1600 px.

## Když se změna neprojeví

Klikněte nahoře na záložku **Actions**. Zelená fajfka znamená, že web je aktualizovaný. Červený křížek znamená chybu, web ale dál běží v poslední funkční verzi.

## Ruční znovusestavení webu

Web se po každé uložené změně sestaví sám. Ručně ho můžete sestavit znovu, když:

- sestavení skončilo červeným křížkem kvůli výpadku na straně GitHubu,
- změna se po několika minutách na webu neobjevila,
- vás o to požádá správce webu.

Postup:

1. Klikněte nahoře na záložku **Actions**.
2. Vlevo vyberte **Sestavení a zveřejnění webu**.
3. Vpravo klikněte na **Run workflow** a v okénku ještě jednou na zelené **Run workflow**.
4. Po chvíli se v seznamu objeví nový běh. Zelená fajfka znamená hotovo, obvykle do dvou minut.

U jednoho konkrétního neúspěšného běhu můžete také kliknout na jeho název a vpravo nahoře zvolit **Re-run all jobs**.

Pokud ani opakované sestavení neskončí zelenou fajfkou, chyba je nejspíš v posledně upraveném souboru. Ozvěte se správci webu a napište, co jste měnili.
