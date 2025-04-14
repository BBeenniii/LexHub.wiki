# LexHub Wiki

Ez a GitHub Wiki tartalmazza a LexHub szoftver teljes dokumentációját, külön szekciókra bontva: felhasználóknak és fejlesztőknek.

---

## 🔍 Tartalomjegyzék

- [Projektáttekintés](#projektáttekintés)
- [Felhasználói dokumentáció](#felhasználói-dokumentáció)
  - [AI Chat használata](#ai-chat-használata)
  - [Lex Search – Ügyvédkeresés](#lex-search--ügyvédkeresés)
  - [Valós idejű chat](#valós-idejű-chat)
  - [Profil szerkesztés](#profil-szerkesztés)
- [Fejlesztői dokumentáció](#fejlesztői-dokumentáció)
  - [Telepítés és futtatás](#telepítés-és-futtatás)
  - [Projektfelépítés](#projektfelépítés)
  - [API dokumentáció (Swagger)](#api-dokumentáció-swagger)
  - [Szerepkörök és jogosultságok](#szerepkörök-és-jogosultságok)
  - [Chatrendszer működése](#chatrendszer-működése)

---

## 🚀 Projektáttekintés

A **LexHub** egy webalapú szoftverplatform, amely lehetővé teszi:

- jogi segítséget kereső felhasználók (seekers) és jogi szolgáltatást nyújtók (providers) regisztrációját
- MI alapú jogeset határozó
- hely (és szakterület) alapú ügyvédkeresés
- valós idejű kommunikációt Socket.IO segítségével

Frontend: React + TailwindCSS + CSS 
Backend: NestJS + TypeORM + MySQL

---

## 🔐 Felhasználói dokumentáció

### AI Chat használata

1. Bejelentkezés után navigálj az **LexSearch** menüre  
2. Írj be egy jogi kérdést vagy leírást az esetrőé 
3. A MI meghatározza milyen szakterületű ügyvédre van szükség 

### Lex Search – Ügyvédkeresés

1. A szakterület beazonosítás után lehet a kereső felületre lépni 
2. Választhatsz a keresési szűrők közül: Közelben / Megye / Város alapján
3. Válassz ügyvédet, majd kezdeményezz vele beszélgetést

### Valós idejű chat

- Ügyvéddel indított kapcsolatnál automatikus beszélgetés jön létre  
- Az üzenetek valós időben frissülnek WebSocket segítségével  
- A **Chatek** oldalon listázhatóak a meglévő kapcsolatok  

### Profil szerkesztés

- A felhasználó saját adatait módosíthatja a **Profil** menüpontban  
- Ügyvédek a szakterületeiket is szerkeszthetik  

---

## 👨‍💻 Fejlesztői dokumentáció

### Telepítés és futtatás

1. Klónozd a repót:
```bash
git clone https://github.com/BBeenniii/LexHub.git
```
2. Frontend:
```bash
cd Frontend
npm install
npm run dev
```
3. Backend:
```bash
cd Backend
npm install
npm run start:debug
```
4. Kötelező `.env` beállítások:
- `OPENAI_API_KEY`
- `OPENCAGE_API_KEY`

---

### Projektfelépítés

- `Frontend/` – React alapú felhasználói felület (Vite + Tailwind + CSS)  
- `Backend/` – NestJS REST + WebSocket API  
- Moduláris szerkezet: auth, lawyer-search, messages, aichat stb.

---

### API dokumentáció (Swagger)

Az API Swagger alapú dokumentációja elérhető:
```
http://localhost:3001/apidoc
```

- Támogatja a POST/GET/PUT végpontokat  
- Minden DTO `@ApiProperty()`-val dokumentálva  
- Bearer token hitelesítés beépítve  

---

### Szerepkörök és jogosultságok

- `seeker`: kereső, jogi képviseletet igénylő  
  - AI Chat, ügyvéd keresés, chatelés, profil  
- `provider`: ügyvéd, aki szolgáltatást nyújt  
  - Saját profil, chatek, szakterületek kezelése  

---

### Chatrendszer működése

- A chat `Socket.IO`-n alapú, valós idejű kapcsolat  
- Üzenetek egy beszélgetéshez tartoznak (conversationId)  
- Minden chat "kapcsolat kezdés" után jön létre  
- Üzenetek mentése WebSocket eseményen keresztül történik, REST API-t nem használ
- REST API-t kizárólag a kapcsolatok betöltéséhez és korábbi üzenetek betöltéséhez használunk  

---


