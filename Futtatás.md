## 1. Szükséges függőségek
- [Node.js](https://nodejs.org/en) (>=24.16.0)
- [MongoDB](https://www.mongodb.com/)
- [FFMPEG](https://ffmpeg.org/)

## 2. Projekt klónolása
- **Stabil verzió (ajánlott):**
```bash
git clone -b main https://github.com/sassvagyok/sasBot.git
```
- VAGY fejlesztés alatt álló, nem stabil funkciókért:
```bash
git clone -b dev https://github.com/sassvagyok/sasBot.git
```

## 3. Első indítás előtt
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

## 4. Indítás
- Ha a fő Discord tokennel akarod futtatni:
```
npm start
```
- Ha a tesztelős Discord tokennel akarod futtatni:
```
npm run dev
```

## 5. [Opcionális konfiguráció](https://github.com/sassvagyok/sasBot/wiki/Konfigur%C3%A1ci%C3%B3)