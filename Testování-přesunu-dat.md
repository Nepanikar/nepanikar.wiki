### Jak a kde testovat?

* **Android - přes Google Play**
  1. Stáhnout původní appku na GooglePlay (prvně odejít z bety, pokud je člověk zapojený)
  2. Připojit do closed bety a stáhnout novou verzi

* **Android - přes apk**
  1. Stáhnout původní appku - **ne z GooglePlay** ale 1 z těchto **.apk**:
     - [Prázdná appka](https://github.com/cesko-digital/nepanikar/releases/download/dev-0.0.33/nepanikar_v1_testEmpty.apk)
     - [Appka s nějakými přednačtenými daty](https://github.com/cesko-digital/nepanikar/releases/download/dev-0.0.33/nepanikar_v1_testZaznamy.apk)
  2. Poté stáhnout poslední verzi Flutter appky odsud (`app-migration-test` .apk soubor): https://github.com/cesko-digital/nepanikar/releases nebo zkompilovat lokálně

* **iOS - přes TestFlight:**
  1. Připojit do TestFlight a stáhnout nejstarší verzi 1.926 (což je původní appka)
  2. Pak stáhnout nejnovější (> 2.0) verzi na TestFlight

* **iOS - pro devs:**
  1. Stáhnout původní appku:
     - [iOS appka](https://github.com/cesko-digital/nepanikar/releases/download/dev-0.0.33/iOS_Mind.app.zip)
  2. Executable uvnitř zipu přetáhnout do iOS Simulátoru. Nad ní pak zkompilovat lokální Flutter appku.

### Migration status - Android (P - priority, 1 - highest)
- Mé záznamy
  - [x] Sledování nálady (P1)
  - [x] Můj spánek (P1)
  - [x] Deník (P2)
  - [x] Journal (P2)
  - [x] Záznamy jídelníčku (P3)
- Myšlenky na sebevraždu
  - [x] Záchranný plán (P1)
  - [x] Důvody proč ne (P1)
- Chci si ublížit
  - [x] Co mi pomohlo (P1)
  - [x] Záchranný plán (P1)
  - [x] Jak dlouho to zvládám (P1)
- Deprese
  - [x] Plánování aktivit (P3)
  - [x] Co mě potěšilo (P1)
  - [x] Moje úspěchy (P1)
- [x] Poruchy příjmu potravy (P4)
- Kontakty na pomoc
  - [x] Moje kontakty (P3)
  - [x] Krizová zpráva (P2)

Co nemusí: Poruchy p. potravy, Úzkost

### Migration status - iOS (P - priority, 1 - highest)
- Mé záznamy
  - [ ] Sledování nálady (P1)
  - [ ] Můj spánek (P1)
  - [ ] Deník (P2)
  - [ ] Journal (P2)
  - [ ] Záznamy jídelníčku (P3)
- Myšlenky na sebevraždu
  - [ ] Záchranný plán (P1)
  - [ ] Důvody proč ne (P1)
- Chci si ublížit
  - [ ] Co mi pomohlo (P1)
  - [ ] Záchranný plán (P1)
  - [ ] Jak dlouho to zvládám (P1)
- Deprese
  - [ ] Plánování aktivit (P3)
  - [ ] Co mě potěšilo (P1)
  - [ ] Moje úspěchy (P1)
- [ ] Poruchy příjmu potravy (P4)
- Kontakty na pomoc
  - [ ] Moje kontakty (P3)
  - [ ] Krizová zpráva (P2)

Co nemusí: Poruchy p. potravy, Úzkost