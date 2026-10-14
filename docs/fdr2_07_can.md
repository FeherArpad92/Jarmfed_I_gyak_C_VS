---
layout: default
title: 7. Gyakorlat - CAN hálózatok és DBC
parent: Járműfedélzeti Rendszerek II.
nav_order: 7
---

# 7. Gyakorlat: CAN hálózatok és DBC adatbázisok

Az utolsó tematikus rész a modern járművek belső kommunikációs gerincét adó CAN buszról szól, amelyen keresztül az elektronikus vezérlőegységek (ECU) egymással kommunikálnak.

## 1. CAN Hálózatok (Controller Area Network) és a DBC Adatbázisok

A CAN (Controller Area Network) egy robusztus, differenciális jelátvitelre épülő, csillagpont nélküli több-mesteres (multi-master) kommunikációs hálózati protokoll. Differenciális jellege (CAN High és CAN Low vezetékek) kiemelkedő zavarvédettséget (EMC) biztosít, ami elengedhetetlen a járműipari környezetben. A modern gépjárművek belső kommunikációs gerincét ez a buszrendszer alkotja.

A projektünk (`jarmfed_projektfeladatok_v1.dbc`) alapját egy **DBC (Data Base CAN)** fájl képezi. A DBC a járműiparban alkalmazott de facto standard fájlformátum, amely a CAN hálózaton utazó adatok dekódolását írja le az alkalmazási réteg (Application Layer) számára.

### A DBC Fájlok Szerepe a Rendszertervezésben

Egy CAN hálózaton utazó üzenet alapvetően egy azonosítóból (Message ID) és az ahhoz tartozó nyers adatokból (Payload, maximum 8 bájt a standard CAN 2.0A/B esetében) áll. A vevőegység (ECU) számára a nyers bájtsorozat önmagában értelmezhetetlen. A DBC fájl biztosítja az adatbázist, amely definiálja a következő mérnöki paramétereket:
- Milyen ID-vel rendelkező üzenetek (`Message`) vannak definiálva a hálózaton.
- A 8 bájtos adatmezőn belül az egyes jelek (`Signal`, például kormányszög, keréksebesség) hányadik bittől kezdődnek (Start Bit) és milyen hosszúságúak (Bit Length).
- A nyers adatok fizikai mennyiségekké alakításához szükséges transzformációs konstansokat (Factor és Offset).

A mikrokontroller CAN vezérlőjének konfigurálása (szűrők, maszkok beállítása a hardveres Message Object-ekhez), valamint az üzenetek szoftveres összeállítása általában külső kódgenerátor eszközökkel történik a DBC fájl alapján, vagy erre felkészített függvénykönyvtárak (CAN Libs) hívásán keresztül valósul meg a gyakorlatban.
