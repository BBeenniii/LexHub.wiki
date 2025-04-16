# LexHub – Fejlesztői dokumentáció

Ez a dokumentáció a LexHub fejlesztői részleteit tartalmazza: rendszerindítás, fájlstruktúra, API dokumentáció, környezeti változók és használt technológiák.

## Tartalomjegyzék

- [Telepítés és futtatás](#-telepítés-és-futtatás)
- [.env fájl és API kulcsok](#-env-fájl-tartalma)
- [Projektstruktúra](#-projektstruktúra)
- [API dokumentáció (Swagger)](#-api-dokumentáció-swagger)
- [Használt technológiák](#-használt-technológiák-és-csomagok)
- [Egyéb fejlesztői információk](#-egyéb-hasznos-tudnivalók)
- [Linkek és források](#-linkek-és-források)
- [További dokumentációk](#-további-dokumentációk)

---

## 🚀 Telepítés és futtatás

1. Klónozd a repót:
```bash
git clone https://github.com/BBeenniii/LexHub.git
```

2. Frontend indítása:
```bash
cd frontend
npm install
npm run dev
```

3. Backend indítása:
```bash
cd backend
npm install
```

### 🔑 .env fájl tartalma

```env
OPENAI_API_KEY=YOUR_OPENAI_KEY
OPENCAGE_API_KEY=YOUR_OPENCAGE_KEY
```

🔗 API kulcs igénylés:
- [OpenAI](https://platform.openai.com/account/api-keys)
- [OpenCage](https://opencagedata.com/api)

```bash
npm run start:dev
```

---

## 📁 Projektstruktúra

```
LexHub/
├── backend/              # NestJS + TypeORM backend 
│   ├── src/
│   │   ├── aichat/       # Jogeset azonosítás OpenAI apival
│   │   ├── auth/         # Autentikáció (seeker + provider)
│   │   ├── chat/         # WebSocket műveletek
│   │   ├── lawyer-search/      # Ügyvédkeresés szűrőkkel
│   │   ├── location-validator/ # Város / megye validáció OpenCage alapján
│   │   ├── messages/     # Beszélgetések és üzenetek kezelése
│   │   └── seeder/       # manuális seeder seeker és provider táblákhoz
│   └── .env              # API kulcsok
├── frontend/             # React + Tailwind frontend
│   ├── src/
│   │   ├── components/   # UI komponensek
│   │   ├── context/      # SocketContext + auth utils
│   │   ├── style/        # CSS + Tailwind
│   │   ├── types/        # Interfacek
│   │   └── utils/        # Token kezelés, login utils
```

---

## 📚 API dokumentáció (Swagger)

A backend elindítása után a Swagger dokumentáció itt érhető el:

```
http://localhost:3001/apidoc
```

- Az összes REST endpoint dokumentálva van
- DTO-k `@ApiProperty`-val ellátva
- WebSocket eseményeket is tartalmazzák (dummy)

---

## 📦 Használt technológiák és csomagok

| Csomag neve        | Funkció |
|--------------------|---------|
| NestJS             | Backend keretrendszer |
| TypeORM            | ORM – adatbázis-kezelés |
| MySQL2             | MySQL adatbázis driver |
| bcrypt             | Jelszóhashelés |
| axios              | Külső API-hívások (OpenCage) |
| openai             | AI-integráció |
| socket.io          | WebSocket-alapú chat |
| class-validator    | DTO-validáció |
| @nestjs/swagger    | Swagger dokumentáció generálás |

---

## 🖼️ Használt technológiák (badge-ek)

- ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
- ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
- ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
- ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socket.io&logoColor=white)
- ![MySQL](https://img.shields.io/badge/MySQL-00758F?style=for-the-badge&logo=mysql&logoColor=white)
- ![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

---

## 📋 Egyéb hasznos tudnivalók

- A `ValidationPipe` konfigurálva van: `whitelist`, `transform`, `forbidNonWhitelisted`
- A backend `synchronize: true`, de opcionálisan migráció bevezethető

---

## 🧭 Linkek és források

- [NestJS dokumentáció](https://docs.nestjs.com)
- [TypeORM dokumentáció](https://typeorm.io)
- [Swagger (OpenAPI)](https://swagger.io/specification/)
- [OpenAI API](https://platform.openai.com/docs)
- [OpenCage API](https://opencagedata.com/api)
- [Socket.IO dokumentáció](https://socket.io/docs/v4/)
- [bcrypt dokumentáció (npm)](https://www.npmjs.com/package/bcrypt)
- [axios dokumentáció](https://axios-http.com/docs/intro)
- [class-validator dokumentáció](https://github.com/typestack/class-validator#validation-decorators)


## 🔗 További dokumentációk

- [👥 Végfelhasználói dokumentáció](https://github.com/BBeenniii/LexHub/wiki/Végfelhasználói-dokumentáció)
