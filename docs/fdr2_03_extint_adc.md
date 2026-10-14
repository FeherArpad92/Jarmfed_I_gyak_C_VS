---
layout: default
title: 3. Gyakorlat - Külső megszakítás és ADC
parent: Járműfedélzeti Rendszerek II.
nav_order: 3
---

# 3. Gyakorlat: Analóg Szenzorok Illesztése (ADC) és Külső Eseménykezelés (External Interrupts)

A járműipari vezérlőrendszerek (ECU-k) döntéshozó algoritmusaik során a fizikai környezetből származó adatokra támaszkodnak. Ezek az adatok gyakran folytonos, analóg feszültségjelek formájában érkeznek (például fojtószelep-állás, pedálpozíció, vagy hőmérséklet-szenzorok felől). Ebben a fejezetben az Analóg-Digitál Konverter (ADC) működésének elméleti és gyakorlati hátterét, valamint a diszkrét hardveres események (külső megszakítások) kezelését tárgyaljuk.

## 1. Külső Megszakítások (External Interrupts) Járműipari Alkalmazása

Amíg a belső időzítő (Timer) megszakítások periodikus, determinisztikus feladatütemezésre szolgálnak, a külső megszakítások aszinkron hardveres események azonnali detektálására hivatottak. Ilyen esemény lehet egy járműipari mikrokontrollernél a főtengely-jeladó (Crankshaft Position Sensor) fogainak érzékelése (ahol a felfutó vagy lefutó él detektálása kritikus a gyújtásidőpont kiszámításához), vagy egy vészleállító kapcsoló (Emergency Stop) aktiválása.

A projektünkben az `INT0` külső megszakítást konfiguráljuk:

```c
void external_int_init(void)
{
    // A külső megszakítás kiváltó eseményének (trigger) konfigurálása.
    // Az ISC (Interrupt Sense Control) bitek beállítása (ISC01=1, ISC00=0) 
    // lefutó élt (Falling Edge) határoz meg. Ez azt jelenti, hogy a megszakítás 
    // a logikai magas szintből (5V) alacsony szintbe (0V) történő átmenetkor generálódik.
    EICRA = (1<<ISC01) | (0<<ISC00); 
    
    // Az INT0 forrás megszakítás-kérésének engedélyezése
    EIMSK = (1<<INT0); 
}
```

Az eseményre reagáló megszakítást kiszolgáló rutin (ISR) egy szoftveres prellmentesítő (debounce) mechanizmussal van ellátva, amely elengedhetetlen a mechanikus kontaktusok zajának kiszűréséhez:

```c
// Szoftveres holtidő-számláló a tranziens rezgések (bouncing) kizárására
volatile uint8_t PD0_re_enable_cnt = 0;
#define PD0_ENA_DELAY 80 // 80 * 10ms = 800ms holtidő

ISR(INT0_vect)
{
    // A megszakítási esemény feldolgozása kizárólag akkor történik meg,
    // ha a definiált holtidő (delay) már letelt az előző esemény óta.
    if(PD0_re_enable_cnt == PD0_ENA_DELAY)
    {
        PORTA ^= 0xff; // Teszt funkció: Kimeneti állapot invertálása
        PD0_re_enable_cnt = 0; // Holtidő-számláló nullázása (újraindítása)
    }
}
```

## 2. Az Analóg-Digitál Átalakítás (ADC) Mérnöki Alapjai

A szenzorok analóg kimeneti feszültségét a mikrokontroller egy A/D átalakító segítségével kvantálja diszkrét digitális értékekké. A folyamat két legfontosabb paramétere a mintavételi frekvencia (Sampling Rate) és a felbontás (Resolution). 
- A **mintavételi frekvencia** meghatározza, hogy az ADC másodpercenként hányszor vesz mintát a folytonos jelből (összhangban a Nyquist-Shannon mintavételi tétellel).
- A **felbontás** (esetünkben 10 bit) határozza meg, hogy a referenciatartomány (0-5V) hány kvantálási szintre (0-1023) oszlik fel. A kvantálási zaj és a mérés pontossága közvetlenül ettől függ.

### 2.1 Az ADC Inicializálása

```c
void ad_init(void)
{
    // ADMUX: A/D Multiplexer Selection Register
    // REFS0 = 1: A referncia feszültség konfigurálása az AVCC lábra kapcsolt tápfeszültségre (5V).
    // A MUX csatornaválasztó bitek (MUX4:0) alapértelmezetten 0-k, 
    // ami az ADC0 csatorna (PF0 láb) mintavételezését jelenti.
    ADMUX = (1<<REFS0); 
    
    // ADCSRA: A/D Control and Status Register A
    // ADEN: A/D konverter hardveres moduljának engedélyezése.
    // ADIE: ADC megszakítás engedélyezése (a konverzió végén az ISR automatikusan meghívódik).
    // ADPS2..0: ADC órajelének előosztása (128). A pontos konverzióhoz az ADC órajelének 
    // jellemzően 50 kHz és 200 kHz közé kell esnie.
    ADCSRA = (1<<ADEN) | (1<<ADIE) | (1<<ADPS2) | (1<<ADPS1) | (1<<ADPS0); 
}
```

### 2.2 Konverzió Indítása és Kiértékelése

A mintavételezés a `ADCSRA` regiszter `ADSC` (Start Conversion) bitjének aktiválásával indítható, tipikusan egy ütemezett feladat (pl. 100 ms-os ciklus) keretében:

```c
if(timer_task_100ms)
{
    // Mintavételezés elindítása
    ADCSRA |= (1<<ADSC);
    
    timer_task_100ms = 0;
}
```

A mérés végeztével a hardver megszakítást generál, amelyben az eredmény kiolvasható. A 10 bites felbontás miatt a nyers ADC érték 0 és 1023 közé esik, melyet egy 16 bites változóban tárolunk:

```c
volatile uint16_t adc_result = 0; // Az eredmény tárolására szolgáló globális változó

ISR(ADC_vect)
{
    // Az ADC regiszter beolvasása automatikusan kiolvassa mind az ADCL (Low), 
    // mind az ADCH (High) bájtokat megfelelő sorrendben.
    adc_result = ADC; 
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
