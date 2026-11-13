# Лабораторная работа №4 — IS-IS (IPv4 / IPv6)

- [Лабораторная работа №4 — IS-IS (IPv4 / IPv6)](#лабораторная-работа-4--is-is-ipv4--ipv6)
  - [1. Цель и требования](#1-цель-и-требования)
  - [2. Задание](#2-задание)
  - [3. Топология и области](#3-топология-и-области)
    - [3.1. Распределение областей и уровней](#31-распределение-областей-и-уровней)
  - [4. IPv4-адресация](#4-ipv4-адресация)
    - [4.1. Транзитные сети](#41-транзитные-сети)
    - [4.2. Loopback0 и внешние соединения](#42-loopback0-и-внешние-соединения)
  - [5. IPv6-адресация](#5-ipv6-адресация)
    - [5.1. Транзитные сети](#51-транзитные-сети)
    - [5.2. Loopback0](#52-loopback0)
  - [6. Конфигурация IS-IS для IPv4](#6-конфигурация-is-is-для-ipv4)
    - [R23 — Area 2222](#r23--area-2222)
    - [R25 — Area 2222](#r25--area-2222)
    - [R24 — Area 24](#r24--area-24)
    - [R26 — Area 26](#r26--area-26)
  - [7. Конфигурация IPv6 Multi-Topology](#7-конфигурация-ipv6-multi-topology)
  - [8. Выбор технологий](#8-выбор-технологий)
    - [8.1. Level 1 и Level 2](#81-level-1-и-level-2)
    - [8.2. NET и System ID](#82-net-и-system-id)
    - [8.3. Integrated IS-IS и Multi-Topology](#83-integrated-is-is-и-multi-topology)
    - [8.4. Point-to-point и ECMP](#84-point-to-point-и-ecmp)
    - [8.5. Существующие статические маршруты](#85-существующие-статические-маршруты)
  - [9. Проверки и результаты](#9-проверки-и-результаты)
    - [9.1. Соседства](#91-соседства)
    - [9.2. LSDB и SPF](#92-lsdb-и-spf)
    - [9.3. Маршруты IPv4 и IPv6](#93-маршруты-ipv4-и-ipv6)
    - [9.4. Проверка связности](#94-проверка-связности)
  - [10. Проверка отказоустойчивости](#10-проверка-отказоустойчивости)
  - [Финальные конфигурации маршрутизаторов](#финальные-конфигурации-маршрутизаторов)

## 1. Цель и требования

Настроить динамическую маршрутизацию IS-IS для IPv4 и IPv6 внутри ISP «Триада» в исходной топологии [лабораторной №1](../lab01/README.md). Обеспечить обмен маршрутами между тремя областями, проверить соседства Level 1 / Level 2, Multi-Topology и работоспособность резервных путей.

## 2. Задание

1. Настроите IS-IS в ISP Триада.
2. R23 и R25 находятся в зоне 2222.
3. R24 находится в зоне 24.
4. R26 находится в зоне 26.
5. Настройка осуществляется одновременно для IPv4 и IPv6.

## 3. Топология и области

```mermaid
flowchart TB
    R23["R23 · Area 2222"]
    R24["R24 · Area 24"]
    R25["R25 · Area 2222"]
    R26["R26 · Area 26"]

    R23 ---|"L1 + L2 · 10.0.0.52/30"| R25
    R23 ---|"L2 · 10.0.0.72/30"| R24
    R24 ---|"L2 · 10.0.0.56/30"| R26
    R25 ---|"L2 · 10.0.0.68/30"| R26
```

### 3.1. Распределение областей и уровней

| Маршрутизатор | Area Address | NET | Соседи IS-IS |
|---|---|---|---|
| R23 | `49.2222` | `49.2222.0000.0000.0023.00` | R25 (L1L2), R24 (L2) |
| R25 | `49.2222` | `49.2222.0000.0000.0025.00` | R23 (L1L2), R26 (L2) |
| R24 | `49.0024` | `49.0024.0000.0000.0024.00` | R23 (L2), R26 (L2) |
| R26 | `49.0026` | `49.0026.0000.0000.0026.00` | R24 (L2), R25 (L2) |

Все четыре маршрутизатора используют стандартный для данного IOS режим **Level-1-2**. 

## 4. IPv4-адресация

IPv4-соединения соответствуют адресному плану лабораторной №1 и сохранены без изменения.

### 4.1. Транзитные сети

| Соединение | Подсеть IPv4 | Интерфейс и адрес A | Интерфейс и адрес B | Соседство |
|---|---|---|---|---|
| R23—R25 | `10.0.0.52/30` | R23 E0/1 `10.0.0.53` | R25 E0/0 `10.0.0.54` | L1L2 |
| R24—R26 | `10.0.0.56/30` | R24 E0/1 `10.0.0.57` | R26 E0/0 `10.0.0.58` | L2 |
| R25—R26 | `10.0.0.68/30` | R25 E0/2 `10.0.0.69` | R26 E0/2 `10.0.0.70` | L2 |
| R23—R24 | `10.0.0.72/30` | R23 E0/2 `10.0.0.73` | R24 E0/2 `10.0.0.74` | L2 |

### 4.2. Loopback0 и внешние соединения

| Устройство | IPv4 Loopback0 | Внешние интерфейсы без IS-IS |
|---|---|---|
| R23 | `10.255.0.23/32` | E0/0 → R22 |
| R24 | `10.255.0.24/32` | E0/0 → R21, E0/3 → R18 |
| R25 | `10.255.0.25/32` | E0/1 → R27, E0/3 → R28 |
| R26 | `10.255.0.26/32` | E0/1 → R28, E0/3 → R18 |

## 5. IPv6-адресация

Для этой лабораторной использован диапазон `2001:DB8:2000::/48`. IPv6 включён только на внутренних соединениях ISP и Loopback0.

### 5.1. Транзитные сети

| Соединение | IPv6-префикс | Адрес A | Адрес B |
|---|---|---|---|
| R23—R25 | `2001:DB8:2000:52::/64` | R23 E0/1 `2001:DB8:2000:52::23/64` | R25 E0/0 `2001:DB8:2000:52::25/64` |
| R24—R26 | `2001:DB8:2000:56::/64` | R24 E0/1 `2001:DB8:2000:56::24/64` | R26 E0/0 `2001:DB8:2000:56::26/64` |
| R25—R26 | `2001:DB8:2000:68::/64` | R25 E0/2 `2001:DB8:2000:68::25/64` | R26 E0/2 `2001:DB8:2000:68::26/64` |
| R23—R24 | `2001:DB8:2000:72::/64` | R23 E0/2 `2001:DB8:2000:72::23/64` | R24 E0/2 `2001:DB8:2000:72::24/64` |

### 5.2. Loopback0

| Устройство | IPv6 Loopback0 |
|---|---|
| R23 | `2001:DB8:2000:FF::23/128` |
| R24 | `2001:DB8:2000:FF::24/128` |
| R25 | `2001:DB8:2000:FF::25/128` |
| R26 | `2001:DB8:2000:FF::26/128` |

## 6. Конфигурация IS-IS для IPv4

На всех маршрутизаторах используется локальный тег процесса `TRIADA`, `metric-style wide` и регистрация изменений соседств. 

### R23 — Area 2222

```cisco
router isis TRIADA
 net 49.2222.0000.0000.0023.00
 metric-style wide
 log-adjacency-changes
!
interface Ethernet0/1
 ip router isis TRIADA
 isis network point-to-point
interface Ethernet0/2
 ip router isis TRIADA
 isis network point-to-point
interface Loopback0
 ip router isis TRIADA
```

### R25 — Area 2222

```cisco
router isis TRIADA
 net 49.2222.0000.0000.0025.00
 metric-style wide
 log-adjacency-changes
!
interface Ethernet0/0
 ip router isis TRIADA
 isis network point-to-point
interface Ethernet0/2
 ip router isis TRIADA
 isis network point-to-point
interface Loopback0
 ip router isis TRIADA
```

### R24 — Area 24

```cisco
router isis TRIADA
 net 49.0024.0000.0000.0024.00
 metric-style wide
 log-adjacency-changes
!
interface Ethernet0/1
 ip router isis TRIADA
 isis network point-to-point
interface Ethernet0/2
 ip router isis TRIADA
 isis network point-to-point
interface Loopback0
 ip router isis TRIADA
```

### R26 — Area 26

```cisco
router isis TRIADA
 net 49.0026.0000.0000.0026.00
 metric-style wide
 log-adjacency-changes
!
interface Ethernet0/0
 ip router isis TRIADA
 isis network point-to-point
interface Ethernet0/2
 ip router isis TRIADA
 isis network point-to-point
interface Loopback0
 ip router isis TRIADA
```

## 7. Конфигурация IPv6 Multi-Topology

Для обеих адресных семей используется **один процесс Integrated IS-IS**. Во всех четырёх итоговых `running-config` присутствует одинаковый блок IPv6:

```cisco
router isis TRIADA
 address-family ipv6
  multi-topology
 exit-address-family
```

IPv6 включён глобально и непосредственно на внутренних интерфейсах и Loopback0. Например, фрагмент R23:

```cisco
ipv6 unicast-routing
!
interface Ethernet0/1
 ipv6 address 2001:DB8:2000:52::23/64
 ipv6 router isis TRIADA
interface Ethernet0/2
 ipv6 address 2001:DB8:2000:72::23/64
 ipv6 router isis TRIADA
interface Loopback0
 ipv6 address 2001:DB8:2000:FF::23/128
 ipv6 router isis TRIADA
```

Аналогичные команды на R24/R25/R26 применены к интерфейсам, указанным в таблице IPv6-адресации. 

## 8. Выбор технологий

### 8.1. Level 1 и Level 2

- **Level 1** — обмен информацией внутри одной области. R23 и R25 в Area 2222 формируют соседство `L1L2`.
- **Level 2** — общая магистраль между областями. R23—R24, R24—R26 и R25—R26 образуют соседства `L2`, несмотря на разные Area Address.

### 8.2. NET и System ID

NET имеет формат `Area Address.System ID.NSEL`: например, на R23 это `49.2222.0000.0000.0023.00`. Адрес области — `49.2222`, System ID — `0000.0000.0023`, NSEL — `00`. 

### 8.3. Integrated IS-IS и Multi-Topology

Процесс `TRIADA` распространяет IPv4- и IPv6-префиксы, а `multi-topology` позволяет вести отдельный расчёт маршрутов для IPv6. В таблицах маршрутизации IPv4-маршруты обозначаются `i L1`/`i L2`, IPv6 — `I1`/`I2`.

### 8.4. Point-to-point и ECMP

На всех четырёх внутренних Ethernet-линках настроено `isis network point-to-point`, поэтому выбор DIS не требуется. При равной стоимости маршрутов к удалённым Loopback0 IS-IS устанавливает два next-hop в таблицу маршрутизации. 

### 8.5. Существующие статические маршруты

Маршруты из [лабораторной №2](../lab02/README.md) на R25 и R26 сохранены без изменений:

| Устройство | Префиксы | Основной next-hop (AD 1) | Резервный next-hop (AD 10) |
|---|---|---|---|
| R25 | `10.30.1.0/24`, `10.30.2.0/24` | `10.0.0.86` (R28) | `10.0.0.70` (R26) |
| R26 | `10.30.1.0/24`, `10.30.2.0/24` | `10.0.0.66` (R28) | `10.0.0.69` (R25) |

На R26 также оставлен статический маршрут `10.255.0.25/32` через `10.0.0.69` с AD 1. Поэтому R26 использует для этого IPv4-префикса **static**, а не динамический IS-IS (AD 115). 

## 9. Проверки и результаты

### 9.1. Соседства

Команды: `show clns neighbors`, `show isis neighbors`.

| Соединение | Тип | Итоговый статус |
|---|---|---|
| R23 ↔ R25 | L1L2 | `UP`, `M-ISIS` |
| R23 ↔ R24 | L2 | `UP`, `M-ISIS` |
| R24 ↔ R26 | L2 | `UP`, `M-ISIS` |
| R25 ↔ R26 | L2 | `UP`, `M-ISIS` |

### 9.2. LSDB и SPF

На R26 команда `show isis database` показала:

```text
IS-IS Level-1 Link State Database:
R26.00-00

IS-IS Level-2 Link State Database:
R23.00-00
R24.00-00
R25.00-00
R26.00-00
```


### 9.3. Маршруты IPv4 и IPv6

| Устройство | Назначение | IPv4 | IPv6 |
|---|---|---|---|
| R23 | Loopback0 R25 | `i L1 10.255.0.25/32 [115/20]` | `I1 2001:DB8:2000:FF::25/128 [115/20]` |
| R23 | Loopback0 R24 | `i L2 10.255.0.24/32 [115/20]` | `I2 2001:DB8:2000:FF::24/128 [115/20]` |
| R23 | Loopback0 R26 | `i L2 10.255.0.26/32 [115/30]`, 2 next-hop | `I2 2001:DB8:2000:FF::26/128 [115/30]`, 2 next-hop |
| R24 | Loopback0 R25 | `i L2 10.255.0.25/32 [115/30]`, 2 next-hop | `I2 2001:DB8:2000:FF::25/128 [115/30]`, 2 next-hop |
| R26 | Loopback0 R23 | `i L2 10.255.0.23/32 [115/30]`, 2 next-hop | `I2 2001:DB8:2000:FF::23/128 [115/30]`, 2 next-hop |
| R26 | Loopback0 R25 | `S 10.255.0.25/32` (AD 1) | `I2 2001:DB8:2000:FF::25/128 [115/20]` |

На R23 финальная таблица для R26:

```text
Routing entry for 10.255.0.26/32
  Known via "isis", distance 115, metric 30, type level-2
  Routing Descriptor Blocks:
    10.0.0.74, via Ethernet0/2
  * 10.0.0.54, via Ethernet0/1
```

Для IPv6:

```text
Routing entry for 2001:DB8:2000:FF::26/128
  Known via "isis TRIADA", distance 115, metric 30, type level-2
  Route count is 2/2
  Routing paths:
    FE80::A8BB:CCFF:FE01:9000, Ethernet0/1
    FE80::A8BB:CCFF:FE01:8020, Ethernet0/2
```

### 9.4. Проверка связности

| Тест | Фактический результат |
|---|---|
| R23 → R25, IPv4 Loopback0, source Loopback0 | ICMP 5/5 |
| R25 → R23, IPv4 Loopback0, source Loopback0 | ICMP 5/5 |
| R23 → R25, IPv6 Loopback0 | ICMP 5/5 |
| R25 → R23, IPv6 Loopback0 | ICMP 5/5 |
| R24 → R25, IPv4 Loopback0, source Loopback0 | ICMP 5/5 |
| R24 → R25, IPv6 Loopback0 | ICMP 5/5 |
| R23 → R24, IPv6 Loopback0 | ICMP 5/5 |
| R23 → R26, IPv4 Loopback0, source Loopback0 | ICMP 5/5 |
| R23 → R26, IPv6 Loopback0 до отказа | ICMP 5/5 |

До включения IS-IS попытка R23 достигнуть IPv6 Loopback0 R26 завершалась `% No valid route for destination`. После распространения маршрутов через IS-IS IPv6 ping стал успешным.

## 10. Проверка отказоустойчивости

Проверено отключение **R23 Ethernet0/2** (соединение R23—R24). Перед отключением маршруты к Loopback0 R26 имели два next-hop с метрикой 30. После `shutdown` соседство R24 исчезало, а маршрутизатор R23 оставлял единственный путь через R25.

| Проверка | Во время отказа R23—R24 | После `no shutdown` |
|---|---|---|
| Соседство R23—R24 | Отсутствует | L2 `UP` |
| IPv4 к `10.255.0.26/32` | Один next-hop `10.0.0.54`, E0/1 | Два next-hop: `10.0.0.54` и `10.0.0.74` |
| IPv6 к `2001:DB8:2000:FF::26/128` | Один next-hop `FE80::A8BB:CCFF:FE01:9000`, E0/1 | Два next-hop: R25 и R24 |
| Метрика маршрутов к R26 | 30 | 30 |
| IPv4 ping R23 → R26 (source Lo0) | **5/5** | До отказа **5/5** |
| IPv6 ping R23 → R26 | **5/5** | До отказа **5/5** |

IPv4 traceroute при отказе показал фактический резервный путь:

```text
R23#traceroute 10.255.0.26 source Loopback0
  1 10.0.0.54 1 msec 1 msec 0 msec
  2 10.0.0.70 0 msec * 1 msec
```

После первого восстановления канала R23—R24 соседство сразу имело статус `UP`, но в одном из выводов таблицы маршрутизации временно оставался только один next-hop. Повторные проверки `show isis topology`, LSDB и IPv4/IPv6 RIB подтвердили восстановление двух путей. При повторном IPv6-тесте `no shutdown` также вернул два next-hop.

**Результат:** во время отказа подтверждена доступность R26 по IPv4 и IPv6 через R25

## Финальные конфигурации маршрутизаторов

| Маршрутизатор | Конфигурация | Область IS-IS |
|---|---|---|
| R23 | [`configs/R23.txt`](configs/R23.txt) | 2222 |
| R24 | [`configs/R24.txt`](configs/R24.txt) | 24 |
| R25 | [`configs/R25.txt`](configs/R25.txt) | 2222 |
| R26 | [`configs/R26.txt`](configs/R26.txt) | 26 |
