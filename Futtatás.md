## Futtatás
### Szükséges függőségek
- Node.js 22.x<=
- MongoDB
- FFMPEG

### Projekt klónolása
- **Stabil verzió:**
```bash
git clone -b main https://github.com/sassvagyok/sasBot.git
```
- VAGY fejlesztés alatt álló, nem stabil funkciókért:
```bash
git clone -b dev https://github.com/sassvagyok/sasBot.git
```

### Első konfiguráció
1. Nevezd át a `.env.example` fájlt `.env`-re és töltsd fel adatokkal:
```
mainToken=[Fő Discord token]
testToken=[Másodlagos Discord token, ha tesztelnél (elhagyható)]
mongooseConnectionString=[Mongoose connection string, adatbázist használó funkciókhoz]
geniusToken=[Genius lyrics API key, enélkül a zeneszöveg lekérdezés megbízhathatlanul működhet]
devServerId=[Szerver, ahová a bot logol]
errorChannelId=[Csatorna a devServer-en, ahová a hibaüzenetek érkezzenek]
feedbackChannelId=[Csatorna a devServer-en, ahová a visszajelzések érkezzenek]
```
2. Futtasd az alábbi parancsot:
```
npm install
```

### Indítás
- Ha a fő Discord tokennel akarod futtatni:
```
npm start
```
- Ha a tesztelős Discord tokennel akarod futtatni:
```
npm run dev
```