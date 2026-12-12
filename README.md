# Fabrikslinjen

Fabrikslinjen is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://fabrikslinjen.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/fabrikslinjen

> Lägg stegen i rätt ordning: från råvara till färdig produkt och vidare till resten. Femton kedjor i tre nivåer – papper, glas, metall, plast, kompost och biogas.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Lägg stegen i rätt ordning: från råvara till färdig produkt och vidare till resten. Femton kedjor i tre nivåer – papper, glas, metall, plast, kompost och biogas.

![Fabrikslinjen](public/kort.png)

**Spela:** https://fabrikslinjen.skolappar.org · **På Skolappar:** [skolappar.org/app/fabrikslinjen](https://www.skolappar.org/app/fabrikslinjen) · öppen källkod (MIT)

## Om appen

Fabrikslinjen är ett ordningsspel om industriella processer för teknik i åk 7–9. Varje uppgift visar en tom kedja med fyra steg och en hög med blandade stegkort. Eleven trycker på det kort som är nästa steg; rätt kort flyttar in i kedjan, fel kort kostar ingenting men ger en ledtråd, och efter två fel pulserar rätt kort.

Femton kedjor i tre nivåer: Återvinningen (tidning till nytt papper, glasflaska till nytt glas, konservburk till ny stålplåt, PET-flaska till ny plast, matavfall till biogas), Råvaran blir produkt (grus till glas, malm till stål, trä till papper, mjöl till bröd, mjölk till ost) och Resten som blir något (returpapper till wellpapp, glas till glasull, slagg till vägbyggnad, rötrester till biogödsel, sågspån till pellets).

Efter varje kedja kommer en förklaring som både skrivs och läses upp, så att eleven hör varför ordningen inte kan bytas. Stjärnor delas ut för kedjor utan felgissning; ingen klocka, inget som tar slut och ingen förlust. En vuxenruta på startsidan anger vad appen tränar, Lgr22-punkterna med exakta citat och vilka källor uppgifterna bygger på.

Gratis, kontofri och reklamfri. Inga länkar ut, ingen spårning, inga personuppgifter. Allt ljud är förinspelade mp3-filer och appen fungerar även helt utan ljud.

## Läroplanen

Fabrikslinjen följer Lgr22 och tränar det här centrala innehållet:

- **Teknik, åk 7–9 – Teknik, människa, samhälle och miljö:** Konsekvenser av teknikval utifrån ekologiska, ekonomiska och sociala aspekter av hållbar utveckling. (TK.7-9.1.3)
- **Teknik, åk 7–9 – Tekniska lösningar:** Bearbetning av råvara till färdig produkt och hantering av avfall i någon industriell process, till exempel vid tillverkning av livsmedel och förpackningar. (TK.7-9.2.4)

## Om Skolappar

Fabrikslinjen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Fabrikslinjen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
