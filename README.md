# Mathsnake

Ormen som matte: ät äpplet med rätt svar och ormen blir längre, fel svar krymper den. En minut per omgång – inga texter att läsa, bara siffror, äpplen och en orm.

![Mathsnake](public/kort.png)

**Spela:** https://mathsnake.skolappar.org · **På Skolappar:** [skolappar.org/app/mathsnake](https://www.skolappar.org/app/mathsnake) · öppen källkod (MIT)

## Läroplanen

Mathsnake följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Taluppfattning och tals användning:** Metoder för beräkningar med naturliga tal, vid huvudräkning, överslagsräkning och skriftlig beräkning. Användning av digitala verktyg vid beräkningar. (MA.1-3.1.7)

## Om Skolappar

Mathsnake är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Mathsnake körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Form och bildspråk

Regeln för den här åldern (förskoleklass–åk 2) är **inga ord i spelvyn**:

| Vad | Hur |
|---|---|
| Frågan | stora siffror och ett räknetecken, inget mer |
| Svaren | tre röda äpplen med vita siffror |
| Poängen | äpple + siffra i hörnet |
| Tiden | en grön linje som krymper, röd sista tiondelen |
| Slutet | äpple, siffra, en grön uppspelningsknapp |
| Styrning | tummen: spaken dyker upp där tummen sätts (Roblox-principen) |
| Peka-dit | ett kort tryck på ett äpple – ormen hittar vägen själv |

Text finns bara på startskärmen, där en vuxen läser.

## Spelregler

- Ormen går i ett rutnät (9–19 kolumner beroende på skärm, 11 rader).
- Två sätt att styra: håll tummen och dra (spaken följer tummen, släpper man
  fortsätter ormen åt samma håll) eller peka på ett äpple och låt ormen gå dit.
- Rätt äpple: ormen växer ett led, ny fråga, tre nya äpplen, något snabbare.
- Fel äpple: ormen krymper två led, äpplet byts mot ett annat fel svar och
  frågan står kvar.
- Vägg och egen kropp stoppar ormen men avslutar inte omgången – bara tiden
  kan ta slut. Inget barn blir "dött" av ett misstag.
- Frågorna trappas: plus inom 10 → plus inom 20 → blandat plus/minus inom 20.

## Filer

```
public/index.html      skal, SEO/AEO, JSON-LD, startskärm injicerad av start_screen.py
public/styles.css      delat formspråk (papper #faf7f2, Fredoka, en accentfärg)
public/app.js          spel, rendering på canvas, ljud, testkrok window.__snake
public/kort.png        katalogbild 1200×900 från riktig skärmdump
make_assets.py         ikon, favicon, og-bild (PIL)
deploy/nginx.conf      statisk servering, cache-rubriker
```

## Testkrok

`window.__snake` exponerar `S` (tillstånd), `tick()`, `sväng(dx,dy)`,
`starta()`, `sättFråga(a,b,op)`, `sättÄpplen([...])`, `placeraOrm([...])` –
mekaniken går att verifiera headless utan att spela.

## Publicering

`Dockerfile` serverar `public/` med nginx. Appen körs på shipholm:
<https://mathsnake.shipholm.dev/>. Katalogpost på skolappar.org.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
