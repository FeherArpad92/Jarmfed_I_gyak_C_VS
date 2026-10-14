---
layout: default
title: 1. Gyakorlat - Digitális I/O és ECU alapok
parent: Járműfedélzeti Rendszerek II.
nav_order: 1
---

# 1. Gyakorlat: Elektronikus vezérlőegységek (ECU) alapjai és digitális I/O kezelés

A modern járművek működését tucatnyi, esetenként száznál is több elektronikus vezérlőegység (Electronic Control Unit, ECU) hangolja össze. Ezek az egységek mikrokontrollerekre épülnek, melyek alapvető feladata a fizikai környezetből érkező szenzorjelek beolvasása, a feldolgozás, majd a beavatkozó szervek (aktuátorok) vezérlése. Ebben a fejezetben áttekintjük a mikrokontrollerek alapvető bemeneti és kimeneti (I/O) portjainak konfigurálását, mely minden járműipari szoftverfejlesztés alfája és ómegája.

## 1. Portok és Hardveres Regiszterek

Az AVR architektúrájú mikrokontrollerek esetében a perifériák és a fizikai kivezetések (lábak) kezelése memóriába ágyazott (memory-mapped) hardveres regisztereken keresztül történik. Egy tipikus digitális I/O port működését három alapvető regiszter határozza meg:

- **DDRx (Data Direction Register):** Adatirány-vezérlő regiszter. Ezen regiszter bitjeinek beállításával határozzuk meg, hogy az adott fizikai kivezetés bemenetként (0 logikai érték) vagy kimenetként (1 logikai érték) funkcionáljon.
- **PORTx (Port Data Register):** Adatkimeneti regiszter. 
  - Amennyiben a láb **kimenetként** van konfigurálva, ez a regiszter állítja be a kimeneti feszültségszintet (1 = tápfeszültség, azaz logikai magas szint; 0 = GND, azaz logikai alacsony szint).
  - Amennyiben a láb **bemenetként** funkcionál, a regiszterbe írt 1-es érték aktiválja a mikrovezérlő belső felhúzó ellenállását (pull-up resistor), ami a lebegő bemenetek elkerülése végett kritikus jelentőségű.
- **PINx (Port Input Pins):** Bemeneti állapotregiszter. Ezen keresztül valósul meg a mikrovezérlő fizikai lábain lévő aktuális logikai jelszint kiolvasása.

## 2. A Rendszer Inicializálása

Egy beágyazott szoftver fejlesztésekor az első lépés a hardveres környezet definiálása. A `port_init()` függvény felelős a projekt kezdeti állapotának beállításáért, amely a `main()` függvény legelején kap helyet.

```c
void port_init(void)
{
    // 'A' port konfigurálása: Minden kivezetés kimenet (pl. LED-ek vagy relék vezérlésére)
    DDRA = 0xff; // 0xFF = 11111111 bináris formátumban
    
    // 'F' port konfigurálása: PF0 bemenetként, PF1-PF3 kimenetként definiálva
    // A biteltolásos (shift) operátorok használata az ipari gyakorlatban elvárt,
    // mivel egyértelművé teszi, hogy pontosan melyik hardveres bitet manipuláljuk.
    DDRF = (0<<PF0) | (1<<PF1) | (1<<PF2) | (1<<PF3);
    
    // 'D' port beállítása: PD0 bemenet konfigurálása, belső felhúzó ellenállás aktiválása
    DDRD = (0<<PD0);
    PORTD = (1<<PD0);
    
    // 'B' port beállítása: PB0 bemenet felhúzó ellenállással, mely tipikus kapcsolás
    // digitális szenzorok vagy nyomógombok illesztéséhez.
    DDRB = (0<<PB0);
    PORTB = (1<<PB0);
}
```

### Járműipari relevancia (Pull-up hálózatok)
A belső felhúzó ellenállások alkalmazása a digitális bemeneteken alapvető követelmény. Egy járműben lévő kapcsoló (például egy ajtónyitás-érzékelő) a legtöbb esetben a testre (GND) zár. Ha a kapcsoló nyitott állapotban van, a bemenet feszültségszintje határozatlan (lebegő) lenne, ami a jármű zajos elektromágneses környezetében (induktív terhelések, gyújtásrendszer) téves jelszinteket eredményezne. A belső vagy külső pull-up ellenállás garantálja a stabil logikai magas szintet nyitott áramkör esetén.

## 3. Digitális bemenetek kiolvasása

A bemeneti állapotok lekérdezése bitmaszkolással (bit masking) valósul meg a `PINx` regisztereken keresztül:

```c
// A bitmaszkolás segítségével izoláljuk a vizsgálandó (PB0) bitet.
// Ha a PB0 láb feszültségszintje alacsony (GND-re húzott), a feltétel teljesül.
if((PINB & (1<<PB0)) == 0)
{
    // Beavatkozás a bemeneti esemény hatására, például állapotváltás:
    PORTA ^= 0x01;  // A bitenkénti XOR (Kizáró VAGY) művelet invertálja az aktuális állapotot
}
```

### Tranziensek és Prell-jelenség (Bouncing)
Mechanikus kapcsolók zárásakor és nyitásakor a kontaktusok rugalmassága miatt mikroszekundumos nagyságrendű tranziens rezgések (prell) alakulnak ki. Egy gyorsan futó mikrokontroller ezt a fizikai rezgést több, egymást követő állapotváltásként érzékeli. A megbízható működés érdekében (például egy irányjelző karnál) ezt a jelenséget hardveres (RC szűrők) vagy szoftveres úton (debounce algoritmusok, holtidő beiktatása) feltétlenül kompenzálni kell. 

---

---

## Gyakorlati kód (main.c)

A heti gyakorlati órán elkészített és bemutatott `main.c` forráskód az alábbiakban olvasható:

<details markdown="1">
  <summary>Megoldás megjelenítése (C forráskód)</summary>

  ```c
/******************************************************************************
 * Created:
 * Author :
******************************************************************************/
/******************************************************************************
* Include files
******************************************************************************/
#include <avr/io.h>
#include <inttypes.h>

#define F_CPU 8000000UL
#include <util/delay.h>

/******************************************************************************
* Macros
******************************************************************************/
#define TRUE 1
#define FALSE 0

/******************************************************************************
* Global Variables
******************************************************************************/
uint8_t PB0_pushed = FALSE;

/******************************************************************************
* Local Function Declarations
******************************************************************************/
void port_init(void);

/******************************************************************************
* Local Function Definitions
******************************************************************************/
void port_init(void)
{
	DDRA = 0xff;
	DDRF = (0<<PF0) | (1<<PF1) | (1<<PF2) | (1<<PF3);

	DDRD = (0<<PD0);
	PORTD = (1<<PD0);

	DDRB = (0<<PB0);
	PORTB = (1<<PB0);
}

/******************************************************************************
* Function:         int main(void)
* Description:      main function
* Input:
* Output:
* Notes:
******************************************************************************/
int main(void)
{
	port_init();

	while(1)
	{
		// PB0 gomb: lenyomaskor (egyszer) invertaljuk a PA0 LED-et
		if((PINB & (1<<PB0)) == 0 && PB0_pushed == FALSE)
		{
			PORTA ^= 0x01;
			PB0_pushed = TRUE;
		}

		if((PINB & (1<<PB0)) == (1<<PB0) && PB0_pushed == TRUE)
		{
			PB0_pushed = FALSE;
		}

		// PD0 gomb: amig le van nyomva, a PF1 LED vilagit
		if((PIND & (1<<PD0)) == 0)
		{
			PORTF |= (1<<PF1);
		}
		else
		{
			PORTF &= ~(1<<PF1);
		}

		// Egyszeru szoftveres prellmentesites: ket mintavetel kozott 10 ms varakozas
		_delay_ms(10);
	}
}
  ```
</details>
