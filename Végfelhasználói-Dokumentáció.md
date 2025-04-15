# LexHub – Végfelhasználói dokumentáció

Ez a dokumentáció segít eligazodni a LexHub rendszer használatában.  
Akár jogi konzultációra van szükséged, akár ügyvédet keresel, itt megtalálod. 
Lássuk hogyan működik platform:

---

## 📖 Tartalomjegyzék

- [Mi az a LexHub?](#️-mi-az-a-lexhub)
- [Regisztráció és bejelentkezés](#-regisztráció-és-bejelentkezés)
- [Ügyvéd keresés (Lex Search)](#-ügyvéd-keresés-lex-search)
- [Valós idejű chat (ügyfél)](#-valós-idejű-chat)
- [Profil szerkesztése (ügyfél)](#-profil-szerkesztése)
- [Ügyfél kapcsolat (ügyvéd)](#-ügyfél-kapcsolat)
- [Valós idejű chat (ügyvéd)](#-valós-idejű-chat-1)
- [Profil szerkesztése (ügyvéd)](#-profil-szerkesztése-1)
- [Minimális rendszerkövetelmények](#%EF%B8%8F-minimális-rendszerkövetelmények)
- [Mobilos használat](#-mobilos-használat)
- [Hasznos tudnivalók](#-hasznos-tudnivalók)
- [További dokumentációk](#-további-dokumentációk)

---

## 🗂️ Mi az a LexHub?

A LexHub egy online ügyvéd kereső, kapcsolattartó platform, amely:

- lehetővé teszi ügyvédek keresését szakterület és hely alapján,
- mesterséges intelligencia segítségével beazonosítja az ügy jellegét, 
meghatározza a szükséges jogi képviselő szakterületét,
- valós idejű kommunikációt biztosít ügyfelek és ügyvédek között.

---

## 🔐 Regisztráció és bejelentkezés

1. Nyisd meg a LexHub webalkalmazást (`http://localhost:5173`)
2. Kattints a **Regisztráció** gombra
3. Válaszd ki a szerepköröd:
   - jogi segítséget kereső
   - jogi segítséget nyújtó
4. Töltsd ki a regisztrációs űrlapot
5. A regisztráció után a **Bejelentkezés** felületen jelentkezz be!
---

## 🔍 Ügyvéd keresés (Lex Search)
### Ez leírás a **bejelentkezett ügyfél** felhasználókra vonatkozik.

1. Lépj a **Lex Search** menüpontra
2. Először egy AI chat felületre kerülsz, ahol le írhatod a jogesetet
aminek kapcsán jogi képviselőt keresel, de ha tudod milyen ügyvédet keresel
azonnal tovább is léphetsz a kereső felületre az **Inkább magam választok szakterületet** gombbal.
2.1 Ha használod az AI azonosító funkciót a leírás megadása után kattints a beküldés gombra.
Amennyiben egy valós jogesetet adtál meg pár másodpercen belül meg is kapod a választ milyen
szakterületű jogi képviselőre van szükség, keress ezzel a területtel.
3. Ha nem használtad az AI funkciót válassz szakterületet
4. Ad következő keresési szűrőkből választhatsz:
   - Közelemben (helyadatok használatával)
   - Megye
   - Város
4. A találati listában választhatsz ügyvédet
5. Kattints a **Beszélgetés** gombra az azonnali kapcsolatfelvételhez

---

## 💬 Valós idejű chat

0. Ha nem a **Lex Search** felületet használtad, kattints a navigációs sávon a **Chatek** fülre
1. A baloldali listából választhatsz a korábbi beszélgetéseid közól
2. A beszélgetés során valós idejű a kommunikáció
3. Lehetőséged van szerkeszteni és törölni az általad elküldött üzeneteket, ha az üzenetre kattintasz:
   - Szerkeszteni az elküldéstől számított 1 órán belül lehet
   - Törölni az elküldéstől számított 24 órán belül lehet
[FONTOS]: A kitörölt üzeneteket nem lehet visszaállítani!

---

## 👤 Profil szerkesztése

1. Lépj a **Profil** menüpontra
2. Módosíthatod:
   - Neved
   - E-mail címed
   - Telefonszámod
   - Országod
   - Város / megye
3. Kattints a **Mentés** gombra a változtatások elmentéséhez
---


## 🔍 Ügyfél kapcsolat
### Ez leírás a **bejelentkezett ügyvéd/jogi szolgáltató** felhasználókra vonatkozik.

## 💬 Valós idejű chat

1. Kattints a navigációs sávon a **Chatek** fülre
2. A baloldali listában jelennek meg a potenciális ügyfelek akik fel kívánják venni a kapcsolatot veled
3. A beszélgetés során valós idejű a kommunikáció
4. Lehetőséged van szerkeszteni és törölni az általad elküldött üzeneteket, ha az üzenetre kattintasz:
   - Szerkeszteni az elküldéstől számított 1 órán belül lehet
   - Törölni az elküldéstől számított 24 órán belül lehet
[FONTOS]: A kitörölt üzeneteket nem lehet visszaállítani!

---

## 👤 Profil szerkesztése

1. Lépj a **Profil** menüpontra
2. Módosíthatod:
   - Neved
   - E-mail címed
   - Telefonszámod
   - Országod
   - Város / megye
   - Szakterületeidet frissítheted
3. Kattints a **Mentés** gombra a változtatások elmentéséhez

---

## ⚙️ Minimális rendszerkövetelmények

- Modern webböngésző: Chrome, Firefox, Edge
- Stabil internetkapcsolat

---

## 📱 Mobilos használat

A LexHub felülete teljesen reszponzív, így okostelefonon és táblagépen is kényelmesen használható.  
A funkciók mobilon is teljeskörűen elérhetők.

---

## 📝 Hasznos tudnivalók

- A platform a magyarországi megyék és szakterületek alapján szűr, tehát jelenleg
magyarországon kívül a szolgáltatás nem elérhető
- A chat funkcióhoz be kell jelentkezned
- Az AI válaszai nagyon erős szuggesztiós alapon működik, ha úgy érzed nem
kielégító a szakterület beazonosítása, válassz inkább saját belátásod szerint

---

## 📘 További dokumentációk

- [🧑‍💻 Fejlesztői dokumentáció (GitHub Wiki)](https://github.com/BBeenniii/LexHub/wiki/Fejlesztői-dokumentáció)

---

## 🙏 Köszönjük, hogy a LexHubot használod,
## A LexHub fejlesztői csapata!
### _Holló Benjámin_
### _Macskási Levente_
