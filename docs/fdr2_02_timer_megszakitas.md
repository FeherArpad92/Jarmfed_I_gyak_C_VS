---
layout: default
title: 2. Gyakorlat - Timerek és megszakítások
parent: Járműfedélzeti Rendszerek II.
nav_order: 2
---

# 2. Gyakorlat: Időzítők (Timerek) és Megszakítási rendszerek (Interrupts)

Egy modern járműfedélzeti vezérlőegység (ECU) szoftverének legkritikusabb paramétere a determinizmus: garantálni kell, hogy a vezérlő a szenzorjelekre szigorúan definiált időablakon belül reagáljon. A szoftveres várakozó ciklusok (polling és aktív várakozás) blokkolják a processzort, így gátolják az elvárt valósidejű (real-time) működést. Ezt a problémát hardveres időzítők (timerek) és megszakítási hálózatok alkalmazásával oldjuk meg.

## 1. Hardveres Időzítők (Timerek) Szerepe

A timerek dedikált, a CPU-tól függetlenül működő perifériális egységek, melyek meghatározott órajelfrekvencián inkrementálódnak. Képesek a háttérben időt mérni, és specifikus események (például túlcsordulás vagy egy előre meghatározott összehasonlítási érték elérése) bekövetkeztekor automatikus beavatkozást, vagyis megszakítást generálni a főprogram számára.

A projektünk során a 8-bites `TIMER0` perifériát konfiguráljuk a `timer_init()` függvényben:

```c
void timer_init(void)
{
    // Cél: 10 ms-os bázisidő (tick) előállítása
    // Rendszer órajel (F_CPU) = 8 MHz (8 000 000 Hz)
    // Előosztó (Prescaler): 1024
    // -> Az időzítő működési frekvenciája: 8 MHz / 1024 = 7812,5 Hz
    // -> 1 inkrementálás (lépés) időtartama: 1 / 7812,5 Hz = 128 mikroszekundum (us)
    // 10 ms (10 000 us) elteltéhez szükséges lépésszám: 10 000 us / 128 us ≈ 78 lépés

    // CTC (Clear Timer on Compare Match) üzemmód (WGM01 = 1) és 1024-es előosztó
    // (CS02 = 1, CS00 = 1). A számláló nullázódik, amint eléri az OCR0A értékét.
    TCCR0A = (0<<WGM00) | (1<<WGM01) | (1<<CS02) | (0<<CS01) | (1<<CS00);

    // Összehasonlítási határérték (78 lépés, 0-tól indexelve -> 77),
    // a tényleges periódusidő: 78 * 128 us = 9,984 ms
    OCR0A = 77;

    // Megszakítás (Interrupt) hardveres engedélyezése Compare Match eseményre
    TIMSK0 = (1<<OCIE0A);
}
```

## 2. Megszakítások (Interrupts) Elméleti Háttere

A megszakítás mechanizmusa teszi lehetővé az aszinkron események valósidejű kiszolgálását. 
A polling módszernél (amikor a szoftver egy `while(1)` ciklusban folyamatosan olvassa egy bemenet állapotát) a processzor erőforrásai nagyrészt a várakozásra pazarlódnak el. 
Ezzel szemben a megszakítás vezérelt architektúra esetén a CPU a normál programfutást hajtja végre (például adatok feldolgozását). Amikor a hardveres periféria (esetünkben az időzítő) jelzi, hogy letelt a 10 ms, a processzor elmenti a végrehajtás aktuális állapotát (Program Counter a verembe - stack), és azonnal egy előre definiált memóriacímre ugrik, ahol a megszakítást kiszolgáló rutin (Interrupt Service Routine - ISR) található. A rutin végrehajtása után a processzor folytatja az eredeti feladatát, transzparens módon.

A megszakítások engedélyezéséhez alapfeltétel a globális megszakítás-engedélyező bit beállítása a CPU állapotszavában, melyet a `sei()` makró hívásával érünk el a főprogramban.

```c
// Állapotjelző (flag) változók az ütemező (scheduler) számára.
// A volatile kulcsszó jelzi a fordítónak, hogy a változót a megszakítási rutin
// bármikor módosíthatja, ezért a főciklusban mindig a memóriából kell kiolvasni.
volatile uint16_t timer_cnt = 0;
volatile uint8_t timer_task_10ms = 0, timer_task_100ms = 0, timer_task_500ms = 0, timer_task_1s = 0;

// Az időzítő megszakítási rutinja (minden 10 ms elteltével aszinkron hívódik meg)
ISR(TIMER0_COMP_vect)
{
    timer_cnt++; // Globális időbélyeg (tick) inkrementálása, 1 tick = 10 ms

    // Szoftveres időosztó (Time-slicing) flag-ek beállítása
    if((timer_cnt % 1) == 0) timer_task_10ms = 1;    //   1 * 10 ms
    if((timer_cnt % 10) == 0) timer_task_100ms = 1;  //  10 * 10 ms
    if((timer_cnt % 50) == 0) timer_task_500ms = 1;  //  50 * 10 ms
    if((timer_cnt % 100) == 0) timer_task_1s = 1;    // 100 * 10 ms
}
```

## 3. Determinisztikus Feladatütemezés a Főciklusban

Az ipari jógyakorlat megköveteli, hogy az ISR-ek futási ideje a minimálisra csökkenjen (hogy ne blokkolják más, magasabb prioritású megszakítások kiszolgálását). Ezért az ISR kizárólag logikai jelzőbiteket (flag-eket) állít be, míg az érdemi feladatvégrehajtás (például aktuátorok vezérlése, CAN üzenetek összeállítása) a főprogram ciklusába delegálódik. Ezt kooperatív szoftveres ütemezésnek (Cooperative Multitasking) hívjuk.

```c
while(1)
{
    // A 10 ms-os periódusidejű feladatok blokkja
    if(timer_task_10ms)
    {
        // Példa: Gombok prellmentesítése, vagy gyors lefolyású szenzorok mintavételezése
        timer_task_10ms = 0; // A flag nyugtázása (törlése) a végrehajtás után
    }
    
    // A 100 ms-os periódusidejű feladatok blokkja
    if(timer_task_100ms)
    {
        // Példa: CAN üzenetek kiküldése vagy lassabb állapotgépek frissítése
        PORTF ^= (1<<PF1); // Vizuális visszajelzés (LED invertálása)
        timer_task_100ms = 0;
    }
    
    if(timer_task_500ms)
    {
        PORTF ^= (1<<PF2);
        timer_task_500ms = 0;
    }
    
    if(timer_task_1s)
    {
        PORTF ^= (1<<PF3);
        timer_task_1s = 0;
    }
}
```

---

---

## Gyakorlati kód (main.c)

A heti gyakorlati órán elkészített és bemutatott `main.c` forráskód az alábbiakban olvasható:

<details markdown="1">
  <summary>Megoldás megjelenítése (C forráskód)</summary>

  ```c
/******************************************************************************
 * Created: 2025.09.11.
 * Author : Feher Arpad
******************************************************************************/
/******************************************************************************
* Include files
******************************************************************************/
#include <avr/io.h>
#include <inttypes.h>
#include <avr/interrupt.h>

/******************************************************************************
* Macros
******************************************************************************/
#define TRUE 1
#define FALSE 0

/******************************************************************************
* Global Variables
******************************************************************************/
volatile uint16_t timer_cnt=0;
volatile uint8_t timer_task_10ms = FALSE, timer_task_100ms = FALSE, timer_task_500ms = FALSE, timer_task_1s = FALSE;
uint8_t PB0_pushed = FALSE;

/******************************************************************************
* Local Function Declarations
******************************************************************************/
void port_init(void);
void timer_init(void);

/******************************************************************************
* Local Function Definitions
******************************************************************************/
void port_init(void)
{
	DDRA = 0xff;
	DDRF = (1<<PF0) | (1<<PF1) | (1<<PF2) | (1<<PF3);

	DDRB = (0<<PB0);
	PORTB = (1<<PB0);
}

void timer_init(void)
{
	//Timer0 100Hz, 10 ms
	TCCR0A = (0<<WGM00) | (1<<WGM01) | (1<<CS02) | (0<<CS01) | (1<<CS00);
	OCR0A = 77;
	TIMSK0 = (1<<OCIE0A);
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
	timer_init();
	sei();

	while(1)
	{
		if(timer_task_10ms)
		{
			// a gombot 10 ms-onkent mintavetelezzuk, igy nem kell _delay_ms()
			if((PINB & (1<<PB0)) == 0 && PB0_pushed == FALSE)
			{
				PORTA ^=0x01;
				PB0_pushed = TRUE;
			}

			if((PINB & (1<<PB0)) == (1<<PB0) && PB0_pushed == TRUE)
			{
				PB0_pushed=FALSE;
			}

			PORTF ^= (1<<PF0);
			timer_task_10ms=FALSE;
		}

		if(timer_task_100ms)
		{
			PORTF ^= (1<<PF1);
			timer_task_100ms=FALSE;
		}

		if(timer_task_500ms)
		{
			PORTF ^= (1<<PF2);
			timer_task_500ms=FALSE;
		}

		if(timer_task_1s)
		{
			PORTF ^= (1<<PF3);
			timer_task_1s=FALSE;
		}
	}
}

/******************************************************************************
* Interrupt Routines
******************************************************************************/
ISR(TIMER0_COMP_vect)
{
	timer_cnt++;
	if((timer_cnt % 1) == 0) timer_task_10ms = TRUE;
	if((timer_cnt % 10) == 0) timer_task_100ms = TRUE;
	if((timer_cnt % 50) == 0) timer_task_500ms = TRUE;
	if((timer_cnt % 100) == 0) timer_task_1s = TRUE;
}
  ```
</details>
