## sasBot testreszabása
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