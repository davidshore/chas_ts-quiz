# Mini-Quiz i TypeScript

I denna workshop bygger du ett **mini-quiz i terminalen** helt i **TypeScript**.  
Du kommer steg för steg lära dig att sätta upp projektet, skriva funktioner med typer, och läsa in data från användaren via terminalen.

---

## Mål

- Förstå vad TypeScript är och hur man kör `tsc` (kompilatorn).
- Kunna sätta upp ett projekt och konfigurera `tsconfig.json`.
- Läsa input från terminalen i Node.js.
- Skapa egna typer och funktioner i TypeScript.
- Bygga ett litet quiz där man kan svara på frågor.

---

## Steg 1 – Skapa package.json

```bash
npm init -y
```

Detta skapar en `package.json` som håller koll på ditt projekt.

---

## Steg 2 – Installera TypeScript och Node-typer

Installera TypeScript och typdefinitioner för Node:

```bash
npm i -D typescript @types/node
```

---

## Steg 3 – Skapa `tsconfig.json`

Generera en `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "CommonJS",
    "rootDir": "src",
    "outDir": "dist",
    "strict": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

En `tsconfig.json` styr hur TypeScript kompilerar din kod.  
`rootDir` är var dina källfiler finns, `outDir` är vart den kompilerade koden ska hamna.

---

## Steg 4 – Första programmet

1. Skapa mappen `src/` och filen `index.ts`.
2. Skriv en rad kod:

```ts
console.log("Hej från TypeScript!");
```

3. Lägg till scripts i `package.json`:

```json
"scripts": {
  "build": "tsc",
  "start": "node dist/index.js"
}
```

4. Kör programmet:

```bash
npm run build
npm start
```

---

## Steg 5 – Läsa input från terminalen

Nu vill vi prata med användaren. Vi använder `readline` some är en del av node:

```ts
import readline from "node:readline";
import type { Interface } from "node:readline"; // Här importeras bara typer

const rl: Interface = readline.createInterface({
  input: process.stdin,
  output: process.stdout,
});

rl.question("Vad heter du? ", (answer) => {
  console.log("Hej " + answer);
  rl.close();
});
```

---

## Steg 6 – Gör det med async/await

Callback-kod blir snabbt rörig. Skapa därför denna hjälpfunktion:

```ts
// Fråga användaren och returnera svaret som Promise<string>
function ask(rl: readline.Interface, prompt: string): Promise<string> {
  return new Promise((resolve) => rl.question(prompt + " ", resolve));
}
```

Eftersom `await` måste köras inne i en funktion så skapa functionen `main`

- Skapa en `async function main()`
- Innuti funktionen anropa `ask` med `await` och spara svaret i en variabel
- Skriv ut svaret med `console.log`
- Anropa `main()` längst ner i filen

---

## Steg 7 – Ställ en fråga till användaren

En quizfråga behöver:

- En text (själva frågan)
- Ett korrekt svar

Definiera denna typ `Question` i TypeScript. Därefter:

- Skapa ett question-objekt som följer typen: `let question: Question =  //Ditt objekt här`
- Ställ din fråga till användaren i funktionen `main` och kolla om svaret matchar svaret i question-objektet

---

## Steg 8 – Funktion för att kolla svar

Skriv en funktion som:

- Tar in ett question-object och ett svar från användaren
- Jämför svaret mot det rätta
- Skriver ut om svaret var rätt eller fel
- Använd nu denna funktion i kommunikationen med användaren i `main`.

---

## Steg 9 – Flera frågor

- Skapa en array med flera frågor
- Loopa igenom frågorna och ställ dem en efter en
- Håll koll på antal rätt och skriv ut poängen i slutet

---

## Steg 10 – Extra-utmaningar

- Låt vissa frågor ha olika typer på svaret (`string | number | boolean`)
- Lägg till ett fält `help?: string` som ger en ledtråd
- Bygg ett poängsystem (ex. +2 för rätt, -1 för fel)

---

## Steg 11 – Success ✅

När du är klar kan du:

- Sätta upp ett TypeScript-projekt från grunden
- Använda `tsc` för att kompilera och `node` för att köra
- Skapa egna typer för data
- Läsa input från terminalen både med callback och async/await
- Skriva funktioner med tydliga typer, parametrar och returvärden

---

## Vidare läsning

- [Basic Types](https://www.typescriptlang.org/docs/handbook/2/basic-types.html)
- [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [Node.js Readline](https://nodejs.org/api/readline.html)
