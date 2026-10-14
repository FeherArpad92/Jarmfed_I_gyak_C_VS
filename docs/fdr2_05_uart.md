---
layout: default
title: 5. Gyakorlat - UART soros kommunikáció
parent: Járműfedélzeti Rendszerek II.
nav_order: 5
---

# 5. Gyakorlat: Soros kommunikáció (UART)

Ez a gyakorlat a kommunikációs perifériákkal foglalkozik, elsőként a soros UART (Universal Asynchronous Receiver-Transmitter) kommunikációval. Bár a járműveken belül az elektronikus vezérlőegységek (ECU) leginkább a CAN buszt alkalmazzák egymás közötti kommunikációra (ld. a következő gyakorlatot), bizonyos esetekben (például tesztelés, diagnosztika, vagy egyszerűbb szenzorok illesztése esetén) az UART kommunikáció a mai napig elterjedt szabványnak számít.

## 1. Az UART Kommunikáció alapjai

Az UART egy soros adatátviteli protokoll. A "soros" kifejezés azt jelenti, hogy az adatokat nem egyszerre, párhuzamosan küldjük át több vezetéken, hanem egyetlen vezetéken, bitenként egymás után. Ez járműipari és ipari környezetben kiemelten fontos, mivel radikálisan csökkenti a szükséges kábelek számát, ezáltal a kábelkorbácsok súlyát és a gyártási költségeket is.

### Hogyan működik az aszinkron adatátvitel?

A kommunikáció "aszinkron", azaz a felek (például a mikrokontroller és egy tesztszámítógép) között nincs egy különálló vezeték az órajel (szinkronizációs jel) továbbítására. 
Mivel nincs közös fizikai órajel, a két eszköznek előzetesen, rendkívül pontosan meg kell egyeznie abban, hogy milyen sebességgel küldik és fogadják a biteket. Ezt az adatátviteli sebességet **Baud-rate**-nek nevezzük, amelynek mértékegysége a bit/másodperc (bps). 
Ha az adó másodpercenként 9600 bitet küld a hálózatra, a vevőnek is pontosan ilyen időzítéssel kell mintavételeznie a jelet a vezetéken, ellenkező esetben az adatok értelmezhetetlenek lesznek.

### Az UART Inicializálása (Baud-rate beállítása)

A projektünk `main` függvényében a periféria konfigurálása az `uart_0_init(51);` függvényhívással történik. Kiemelten fontos megérteni, hogy a paraméterként átadott `51`-es érték hogyan származtatható a hardver működési paramétereiből.

A mikrokontroller egy belső regisztert (UBRR - USART Baud Rate Register) használ a megfelelő adatátviteli sebesség előállításához. Ezt az értéket a rendszer órajele (F_CPU) és a kívánt Baud-rate alapján számítjuk ki az alábbi, adatlapban meghatározott egyenlettel:

`UBRR = (F_CPU / (16 * Baud)) - 1`

Feltételezve, hogy a mikrokontrollerünk 8 MHz-es (8 000 000 Hz) belső órajellel működik, és a kívánt kommunikációs sebesség 9600 bps, a behelyettesítés a következőképpen alakul:
`8 000 000 / (16 * 9600) - 1 = 8 000 000 / 153600 - 1 = 52,08 - 1 = 51,08`

Mivel a hardveres regiszterbe csak egész számot írhatunk, a kerekített érték **51** lesz. A kerekítésből adódóan az átvitel időzítésében egy minimális, 0.16%-os hiba keletkezik. Az aszinkron kommunikáció hibatűrése miatt (általában 1-2% alatti eltérés megengedett) az adatátvitel ezzel az értékkel is teljesen megbízható marad.

### Adatvétel megszakításokkal (RX Interrupt)

Gépjárműves vezérlőegységeknél kritikus szempont a processzoridő hatékony kihasználása. Ha a szoftver egy végtelen ciklusban folyamatosan azt vizsgálná, hogy érkezett-e új adat a soros porton (ezt nevezzük polling módszernek), a processzor nem lenne képes időben reagálni a többi, fontosabb feladatra (például a CAN üzenetek feldolgozására vagy egy jeladó kiolvasására).

Emiatt az UART kommunikáció során megszakításokat (Interrupts) alkalmazunk. Amikor egy teljes karakter (8 bit adat) sikeresen beérkezik a hardveres vételi pufferbe, a mikrokontroller automatikusan felfüggeszti a főprogram futását, és végrehajtja a vételi megszakítást kiszolgáló rutint (`USART0_RX_vect`):

```c
ISR(USART0_RX_vect)
{
    // UDR0: USART I/O Data Register (Adatregiszter)
    // Az UDR0 regiszter kiolvasásával emeljük ki a beérkezett bájtot.
    // Ennek a műveletnek a hatására a hardver automatikusan üríti a vételi puffert,
    // így az szabaddá válik a következő karakter fogadására.
    char c = UDR0; 
    
    // A beolvasott adat ('c' változó) további feldolgozása ezen a ponton történik.
    // Például: Ha a teszteszközről egy 'L' karakter érkezik, 
    // aktiválhatunk egy diagnosztikai visszajelző LED-et.
}
```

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
void uart_0_init(uint16_t baud);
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

void uart_0_init(uint16_t baud)
{
	UBRR0H = (unsigned char) (baud>>8);
	UBRR0L = (unsigned char) baud;

	UCSR0A = 0;
	UCSR0B = (1<<RXEN0) | (1<<TXEN0) | (1<<RXCIE0);
	UCSR0C = (1<<UCSZ1) | (1<<UCSZ0);	// 8 adatbit, 1 stopbit, nincs paritas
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
