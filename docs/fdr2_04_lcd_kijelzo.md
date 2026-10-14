---
layout: default
title: 4. Gyakorlat - LCD kijelző és adatreprezentáció
parent: Járműfedélzeti Rendszerek II.
nav_order: 4
---

# 4. Gyakorlat: Ember-Gép Interfészek (HMI) és Adatreprezentáció

Egy modern jármű információs kijelzői (műszerfal, infotainment rendszerek) kritikus szerepet játszanak a vezető tájékoztatásában. A nyers szenzoradatok közvetlen megjelenítése értelmezhetetlen lenne az emberi felhasználó számára, ezért az adatokat megfelelő Human-Machine Interface (HMI) keretein belül kell konvertálni és formázni. Ebben a fejezetben az adatreprezentáció, a formázott szövegalkotás (`sprintf`), és egy fizikai karakteres LCD kijelző meghajtásának mérnöki kihívásait vizsgáljuk meg.

## 1. Az LCD Kijelző Hardveres Absztrakciója

A kijelzők (például a gyakran alkalmazott HD44780 vezérlővel szerelt karakteres modulok) működtetése komplex időzítési és inicializációs szekvenciákat igényel. Az ipari szoftverfejlesztésben az ilyen hardver-specifikus feladatokat meghajtókönyvtárak (driverek) mögé absztrahálják, így az applikációs szintű szoftver mentesül a regiszterszintű "bit-tologatás" terhétől.

A projektünk kezdetén az `lcd_init()` függvényhívás felel a kijelző felébresztéséért és kommunikációs paramétereinek beállításáért:

```c
// A mikrokontroller hardveres inicializációs láncolata
port_init();
timer_init();
// ... további perifériák ...
lcd_init(); // Az LCD driver inicializálása
```

Ezek a függvények az `lcd.c` fájlban találhatók meg, melyet az `#include "lcd.h"` betöltésével teszünk elérhetővé a modulunk számára.

## 2. Adatkonverzió és Formázott Karakterláncok (Strings)

A mikrokontroller belső memóriájában az adatok bináris formában (pl. 16-bites kettes komplementer kódolással) tárolódnak. Ahhoz, hogy ezek a kijelzőn ember számára olvasható formában (például ASCII karakterekként) jelenjenek meg, típuskonverzióra van szükség. A C programozási nyelv standard könyvtára (`stdio.h`) erre az `sprintf` (String Print Formatted) függvényt biztosítja.

### 2.1 Szenzoradatok (Pl. Feszültség) Skálázása és Reprezentációja

Egy korábban beolvasott, 10-bites A/D átalakítás eredménye 0 és 1023 közötti értéket vehet fel. Ezt a nyers adatot vissza kell számolni a fizikai mennyiségre (például 0-5000 mV). 

A matematikai konverzió: `Feszültség (mV) = (ADC_érték * 5000) / 1024`

Mivel a köztes szorzás eredménye nagyságrendileg meghaladhatja a 16-bites változók maximális értékét (1023 * 5000 ≈ 5 millió), adatvesztés (overflow) lépne fel. Ezt a változó kiterjesztésével (type casting) küszöböljük ki a 32-bites `uint32_t` tartományra.

```c
void write_voltage(uint16_t ad_res)
{
    // Memóriaterület (buffer) allokálása a formázott karakterláncnak
    char string_for_write_ad[50]; 
    
    // Konverzió fizikai értékre (mV), megakadályozva a túlcsordulást
    int voltage = ((uint32_t)ad_res * 5000) / 1024; 
    
    // A string megformázása: az egész rész (V) és a tört rész (mV) szeparációja.
    // A %03d formátumspecifikátor garantálja, hogy a tört rész mindig 3 karakter
    // széles lesz (vezető nullákkal), elkerülve a vizuális elcsúszást.
    sprintf(string_for_write_ad, "%d.%03d V", voltage/1000, voltage % 1000);
    
    // A kijelző kurzorának pozícionálása, majd az adatmező frissítése
    lcd_set_cursor_position(0);
    lcd_write_string(string_for_write_ad);
}
```

### 2.2 Lebegőpontos (Float) Mennyiségek Kezelése

Beágyazott rendszereknél a hardveres lebegőpontos aritmetikai egység (FPU) gyakori hiánya miatt a `float` típusú változók használata (és az `%f` formátumkód) drasztikusan növeli a lefordított kód méretét és a futásidőt. Ennek áthidalására elterjedt mérnöki módszer a lebegőpontos számok manuális bontása egész és tört részekre, fixpontos aritmetika alkalmazásával.

Példa a $\pi$ értékének kiíratására:
```c
void write_pi(float tort)
{
    char string_for_write[50];
    
    uint8_t int_part = tort; // Az egész rész leválasztása (pl. 3.1415 esetén -> 3)
    
    // A tört rész fixpontossá alakítása (szorzás 1 millióval a precízió megtartásáért)
    uint32_t float_part = (tort - int_part) * 1000000; 
    
    // A %ld (long decimal) formátumkód használata a 32-bites értékhez
    sprintf(string_for_write, "%d.%ld", int_part, float_part);
    
    lcd_set_cursor_position(0);
    lcd_write_string(string_for_write);
}
```

### 2.3 Hardver-diagnosztika: Bináris és Hexadecimális Adatmegjelenítés

A CAN üzenetek vagy egyedi regiszterek diagnosztizálásakor gyakran szükséges a nyers bináris vagy hexadecimális nézet. 

Hexadecimális formátum esetén a beépített `%x` (kisbetűs) vagy `%X` (nagybetűs) formátumkódokat alkalmazzuk:
```c
void write_hexa_num(uint16_t num)
{
    char string_for_write[50];
    sprintf(string_for_write, "0x%04X", num); // 4 karakteres, vezető nullákkal formázott megjelenítés
    lcd_set_cursor_position(0);
    lcd_write_string(string_for_write);
}
```

Bináris ábrázolás esetén (mivel a `%b` nem része a standard C specifikációnak) a programozónak iteratív bitmaszkolással kell előállítania a karakterláncot:
```c
void write_8bit(uint8_t num)
{
    lcd_set_cursor_position(0);
    
    // Ciklus végrehajtása a legnagyobb helyiértékű bittől (MSB) a legkisebbig (LSB)
    for(uint8_t i=0; i<8; i++)
    {
        // Az adott bit maszkolása a helyiértéknek megfelelő eltolással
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
#include <stdio.h>
#include <math.h>
#include "lcd.h"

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
void port_init(void);
void timer_init(void);
void external_int_init(void);
void ad_init(void);
void write_voltage(uint16_t ad_res);
void write_pi(float tort);
void write_8bit(uint8_t num);
void write_hexa_num(uint16_t num);

/******************************************************************************
* Local Function Definitions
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
  ```
</details>
