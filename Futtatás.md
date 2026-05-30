### 1. Szükséges függőségek
- [Node.js](https://nodejs.org/en) (>=24.16.0)
- [MongoDB](https://www.mongodb.com/)
- [FFMPEG](https://ffmpeg.org/)

### 2. Projekt klónolása
- **Stabil verzió (ajánlott):**
```bash
git clone -b main https://github.com/sassvagyok/sasBot.git
```
- VAGY fejlesztés alatt álló, nem stabil funkciókért:
```bash
git clone -b dev https://github.com/sassvagyok/sasBot.git
```

### 3. Első indítás előtt
1. Nevezd át a `.env.example` fájlt a gyökérmappában `.env`-re és töltsd fel adatokkal:
```
mainToken=[Fő Discord token]
testToken=[Másodlagos Discord token, ha tesztelnél]
mongooseConnectionString=[Mongoose connection string]
geniusToken=[Genius lyrics API kulcs]
devServerId=[Szerver, ahová a bot logol]
errorChannelId=[Csatorna a devServer-en, ahová a hibaüzenetek érkezzenek]
feedbackChannelId=[Csatorna a devServer-en, ahová a visszajelzések érkezzenek]
```
> [!WARNING]
> A `testToken`-en kívűl bármelyik mező üresen hagyása megbízhatatlan működést eredményezhet!
2. Telepítsd a szükséges könyvtárakat:
```
npm install
```

### 4. Indítás
- Ha a fő Discord tokennel akarod futtatni:
```
npm start
```
- Ha a tesztelős Discord tokennel akarod futtatni:
```
npm run dev
```

### 5. Opcionális konfiguráció
- A `config.json` módosításával az alábbiak konfigurálhatóak:
  - `status`: a bot státusz üzenete
  - `globallyDisabledCommands`: globálisan kikapcsolt parancsok listája
  - `docsURL`: dokumentáció linkje
  - `inviteURL`: bot meghívó linkje
  - `supportURL`: support szerver meghívó linkje
  - `githubURL`: Github repo linkje
  - `szoharcSaspontMultiplier`: Szóharc sasPontok szorzója
  - `otbetuSaspontBase`: Ötbetű sasPontok alapja
  - `commandSaspontGain`: kapott sasPontok parancs használata után
  - `maxCustomCommands`: maximum hozzáadható egyedi parancsok száma
  - `szoharcRecentWordsNotAllowedFor`: hány játékig nem játszható ugyanaz a szó Szóharcban
  - `szoharcScoreForRepeatingCharacters`: ismétlődő karakterekért kapott pont Szóharcban
  - `szoharcScoreForRareCharacters`: ritka karakterekért kapott pont Szóharcban,
  - `szoharcMultiplierForDailyWord`: kitalált szóért kapott szorzó Szóharcban

<details>
<summary>Alapértelmezett konfiguráció</summary>

```json
{
    "status": "/help",
    "globallyDisabledCommands": [],
    "docsURL": "https://sasbot.mattexyz.com",
    "inviteURL": "https://discord.com/oauth2/authorize?client_id=742556187425505312&permissions=1099816889494&integration_type=0&scope=bot+applications.commands",
    "supportURL": "https://discord.gg/s8XtzBasQF",
    "githubURL": "https://github.com/sassvagyok/sasBot",
    "szoharcSaspontMultiplier": 5,
    "otbetuSaspontBase": 500,
    "commandSaspontGain": 25,
    "maxCustomCommands": 50,
    "szoharcRecentWordsNotAllowedFor": 10,
    "szoharcScoreForRepeatingCharacters": 5,
    "szoharcScoreForRareCharacters": 10,
    "szoharcMultiplierForDailyWord": 2
}
```

</details>