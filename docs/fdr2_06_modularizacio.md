---
layout: default
title: 6. Gyakorlat - Modularizáció (.c és .h fájlok)
parent: Járműfedélzeti Rendszerek II.
nav_order: 6
---

# 6. Gyakorlat: Modularizáció – forrás- és fejlécfájlok (.c és .h)

Az eddigi gyakorlatok során a teljes program egyetlen `main.c` fájlban készült. A perifériák számának növekedésével (portok, Timer0, külső megszakítás, ADC, LCD, UART) ez a fájl egyre hosszabb és nehezebben áttekinthető lett. A járműipari szoftverfejlesztésben a kód **modulokra** bontása alapkövetelmény: egy-egy modul egy jól körülhatárolt feladatért felel, önállóan tesztelhető, és más projektekben is újrafelhasználható. Ebben a gyakorlatban új funkciót nem írunk: a korábbi órákon elkészült perifériainicializáló függvényeket szervezzük ki egy külön `peripherals` modulba. Ez a lépés készíti elő a CAN kommunikációt, amelynek kezelése már egy kész függvénykönyvtárra épül.

## 1. Deklaráció és definíció

A C nyelvben egy függvény **deklarációja** (prototípusa) csak a függvény nevét, visszatérési típusát és paramétereit közli a fordítóval, a **definíciója** pedig a függvény tényleges törzsét tartalmazza:

```c
void ad_init(void);          // deklaráció (prototípus) – ez kerül a .h fájlba

void ad_init(void)           // definíció – ez kerül a .c fájlba
{
    ADMUX = 0;
    ADCSRA = (1<<ADEN) | (1<<ADIE) | (1<<ADPS2) | (1<<ADPS1) | (1<<ADPS0);
}
```

Egy függvényt sok helyen lehet deklarálni, de definiálni a teljes programban csak egyszer szabad. A fordító minden `.c` fájlt külön fordít le (*fordítási egység*), és a függvényhívásokat csak a deklaráció alapján ellenőrzi. A különálló tárgykódokat a **linker** kapcsolja össze a végén: ő keresi meg a hívott függvény definícióját valamelyik másik `.c` fájlban.

## 2. A modul felépítése

Egy modul két fájlból áll:

- **`peripherals.h` (fejlécfájl, interfész):** a modul által kívülről elérhetővé tett függvények deklarációi. Ez írja le, *mit* tud a modul.
- **`peripherals.c` (forrásfájl, implementáció):** a függvények definíciói. Ez írja le, *hogyan* működik a modul.

A modult használó fájl (esetünkben a `main.c`) csak a fejlécfájlt tölti be:

```c
#include <avr/io.h>        // < > : a fordító rendszerkönyvtáraiban keresi
#include "peripherals.h"   // " " : először a projekt saját könyvtárában keresi
```

Az `#include` előfeldolgozó direktíva szó szerint bemásolja a fejlécfájl tartalmát a hívás helyére (ahogy azt a Járműfedélzeti Rendszerek I. tárgy makrókról szóló gyakorlatán láttuk). Ezért a fejlécfájlba **csak deklarációk** kerülnek, függvénytörzsek nem: ha két `.c` fájl is betöltené ugyanazt a definíciót, a linker többszörös definíció miatt hibát jelezne.

### Include guard

Ha egy fejlécfájlt ugyanabban a fordítási egységben többször is betöltünk (például közvetetten, egy másik fejlécfájlon keresztül), a benne lévő típusdefiníciók ütközhetnek. Ezt az úgynevezett *include guard* előzi meg:

```c
#ifndef PERIPHERALS_H_
#define PERIPHERALS_H_

/* ... deklarációk ... */

#endif /* PERIPHERALS_H_ */
```

Az első betöltéskor a `PERIPHERALS_H_` makró még nincs definiálva, ezért a tartalom bekerül és a makró definiálódik. Minden további betöltéskor a teljes tartalom kimarad.

## 3. Mi kerül a modulba és mi marad a main.c-ben?

| Elem | Helye | Indoklás |
|------|-------|----------|
| `port_init`, `timer_init`, `external_int_init`, `ad_init`, `uart_0_init` | `peripherals.c` | Hardverközeli, egyszer lefutó regiszterbeállítások, nem függenek az alkalmazás logikájától |
| a fenti függvények deklarációi | `peripherals.h` | Ezen keresztül éri el őket a `main.c` |
| megszakítási rutinok (`ISR`) | `main.c` | Az alkalmazás globális változóit (ütemező-flagek, `adc_result`) írják |
| `write_voltage`, `write_pi`, … | `main.c` | Az alkalmazás saját megjelenítési logikája |
| `lcd_*` függvények | `lcd.c` / `lcd.h` | A kész LCD meghajtó – a 4. gyakorlat óta ugyanígy, modulként használjuk |

A `peripherals.c` maga is betölti a saját fejlécfájlját. Így a fordító ellenőrzi, hogy a deklarációk és a definíciók megegyeznek-e: egy elírt paramétertípus már fordításkor kiderül, nem csak futás közben.

## 4. Új fájlok felvétele a projektbe (Microchip Studio)

1. A *Solution Explorer* ablakban jobb klikk a projekten → **Add → New Item…**
2. Válasszuk a *Include File* (`.h`) sablont, neve: `peripherals.h`.
3. Ismételjük meg a *C File* (`.c`) sablonnal, neve: `peripherals.c`.
4. Fordítsuk le a projektet (**Build → Build Solution**). A fordító mindkét `.c` fájlt lefordítja, majd a linker összefűzi őket.

Ellenőrzésképp érdemes kipróbálni, mi történik, ha a `main.c`-ből kihagyjuk az `#include "peripherals.h"` sort: a fordító az inicializáló függvények hívásánál *implicit deklaráció* miatt figyelmeztetést, illetve hibát jelez.

---

## Gyakorlati kód

A program működése megegyezik az előző gyakorlat végén elkészült változattal, csak a felépítése változott.

<details markdown="1">
  <summary>peripherals.h</summary>

  ```c
#ifndef PERIPHERALS_H_
#define PERIPHERALS_H_

/******************************************************************************
* Include files
******************************************************************************/
#include <inttypes.h>

/******************************************************************************
* Global Function Declarations
******************************************************************************/
void port_init(void);
void timer_init(void);
void external_int_init(void);
void ad_init(void);
void uart_0_init(uint16_t baud);

#endif /* PERIPHERALS_H_ */
  ```
</details>

<details markdown="1">
  <summary>peripherals.c</summary>

  ```c
/******************************************************************************
* Include files
******************************************************************************/
#include "peripherals.h"
#include <avr/io.h>
#include <inttypes.h>

/******************************************************************************
* Global Function Definitions
******************************************************************************/
void port_init(void)
{
	DDRA = 0xff;
	DDRF = (0<<PF0) | (1<<PF1) | (1<<PF2) | (1<<PF3);	// PF0 = ADC0 bemenet

	DDRD = (0<<PD0);
	PORTD = (1<<PD0);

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

void external_int_init(void)
{
	EICRA = (1<<ISC01) | (0<<ISC00);	// INT0 lefuto el
	EIMSK = (1<<INT0);
}

void ad_init(void)
{
	ADMUX = 0;	// ADC0 csatorna, AREF referencia
	ADCSRA = (1<<ADEN) | (1<<ADIE) | (1<<ADPS2) | (1<<ADPS1) | (1<<ADPS0);
}

void uart_0_init(uint16_t baud)
{
	UBRR0H = (unsigned char) (baud>>8);
	UBRR0L = (unsigned char) baud;

	UCSR0A = 0;
	UCSR0B = (1<<RXEN0) | (1<<TXEN0) | (1<<RXCIE0);
	UCSR0C = (1<<UCSZ1) | (1<<UCSZ0);	// 8 adatbit, 1 stopbit, nincs paritas
}
  ```
</details>

<details markdown="1">
  <summary>main.c</summary>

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
#include <stdio.h>
#include <math.h>
#include "lcd.h"
#include "peripherals.h"

/******************************************************************************
* Macros
******************************************************************************/
#define TRUE 1
#define FALSE 0

#define PD0_ENA_DELAY 80

/******************************************************************************
* Global Variables
******************************************************************************/
volatile uint16_t timer_cnt=0;
volatile uint8_t timer_task_10ms = FALSE, timer_task_100ms = FALSE, timer_task_500ms = FALSE, timer_task_1s = FALSE;
volatile uint8_t PD0_re_enable_cnt=0;
uint8_t PB0_pushed = FALSE;
volatile uint16_t adc_result=0;

/******************************************************************************
* Local Function Declarations
******************************************************************************/
void write_voltage(uint16_t ad_res);
void write_pi(float tort);
void write_8bit(uint8_t num);
void write_hexa_num(uint16_t num);

/******************************************************************************
* Local Function Definitions
******************************************************************************/
void write_voltage(uint16_t ad_res)
{
	char string_for_write_ad[50];
	int voltage = ((uint32_t)ad_res * 5000) /1024; // mV
	sprintf(string_for_write_ad, "%d.%03d V",voltage/1000, voltage % 1000);
	lcd_set_cursor_position(0);
	lcd_write_string(string_for_write_ad);
}

void write_pi(float tort)
{
	char string_for_write[50];
	uint8_t int_part = tort;
	uint32_t float_part = (tort-int_part)*1000000;
	sprintf(string_for_write,"%d.%06lu",int_part,float_part);
	lcd_set_cursor_position(0);
	lcd_write_string(string_for_write);
}

void write_8bit(uint8_t num)
{
	lcd_set_cursor_position(0);
	for(uint8_t i=0;i<8;i++)
	{
		if(num & (1<<(7-i)))
		{
			lcd_write_char('1');
		}
		else
		{
			lcd_write_char('0');
		}
	}
}

void write_hexa_num(uint16_t num)
{
	char string_for_write[50];
	sprintf(string_for_write,"%x",num);
	lcd_set_cursor_position(0);
	lcd_write_string(string_for_write);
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
	external_int_init();
	ad_init();
	lcd_init();
	uart_0_init(51); //9600 baud
	sei();

	while(1)
	{
		if(timer_task_10ms)
		{
			if((PINB & (1<<PB0)) == 0 && PB0_pushed == FALSE)
			{
				PORTA ^=0x01;
				PB0_pushed = TRUE;
			}

			if((PINB & (1<<PB0)) == (1<<PB0) && PB0_pushed == TRUE)
			{
				PB0_pushed=FALSE;
			}

			if(PD0_re_enable_cnt<PD0_ENA_DELAY) PD0_re_enable_cnt += 10;

			timer_task_10ms=FALSE;
		}

		if(timer_task_100ms)
		{
			ADCSRA |= (1<<ADSC);		// uj konverzio inditasa
			PORTA = adc_result>>2;		// 10 bites eredmeny felso 8 bitje a LED-eken

			write_voltage(adc_result);
			//write_pi(M_PI);
			//write_8bit(124);
			//write_hexa_num(0x1F78);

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

ISR(INT0_vect)
{
	if(PD0_re_enable_cnt == PD0_ENA_DELAY)
	{
		PORTA ^=0xff;
		PD0_re_enable_cnt = 0;
	}
}

ISR(ADC_vect)
{
	adc_result = ADC;
}

ISR(USART0_RX_vect)
{
	char c = UDR0;		// a beerkezett bajt kiolvasasa (uriti a veteli puffert)

	UDR0 = c;			// echo: a karaktert visszakuldjuk a kuldonek
}
  ```
</details>
