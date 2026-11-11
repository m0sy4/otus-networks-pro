# Лабораторная работа №3 — OSPFv2 / OSPFv3

- [Лабораторная работа №3 — OSPFv2 / OSPFv3](#лабораторная-работа-3--ospfv2--ospfv3)
  - [1. Цель и требования](#1-цель-и-требования)
  - [2. Задание](#2-задание)
  - [3. Топология и зоны](#3-топология-и-зоны)
    - [3.1. Распределение зон](#31-распределение-зон)
  - [4. IPv4-адресация](#4-ipv4-адресация)
    - [4.1. Транзитные сети](#41-транзитные-сети)
    - [4.2. LAN и Loopback0](#42-lan-и-loopback0)
  - [5. IPv6-адресация](#5-ipv6-адресация)
    - [5.1. Транзитные сети](#51-транзитные-сети)
    - [5.2. LAN и Loopback0](#52-lan-и-loopback0)
  - [6. Конфигурация OSPFv2 (IPv4)](#6-конфигурация-ospfv2-ipv4)
    - [R12 — Area 10](#r12--area-10)
    - [R13 — Area 10](#r13--area-10)
    - [R14 — ABR Area 0 / 10 / 101](#r14--abr-area-0--10--101)
    - [R15 — ABR Area 0 / 10 / 102](#r15--abr-area-0--10--102)
    - [R19 — Totally Stubby Area 101](#r19--totally-stubby-area-101)
    - [R20 — Normal Area 102](#r20--normal-area-102)
    - [Удаление устаревших статических маршрутов](#удаление-устаревших-статических-маршрутов)
  - [7. Конфигурация IPv6 и OSPFv3](#7-конфигурация-ipv6-и-ospfv3)
    - [R12 — IPv6 и OSPFv3 Area 10](#r12--ipv6-и-ospfv3-area-10)
    - [R13 — IPv6 и OSPFv3 Area 10](#r13--ipv6-и-ospfv3-area-10)
    - [R14 — IPv6 и OSPFv3 Area 0 / 10 / 101](#r14--ipv6-и-ospfv3-area-0--10--101)
    - [R15 — IPv6 и OSPFv3 Area 0 / 10 / 102](#r15--ipv6-и-ospfv3-area-0--10--102)
    - [R19 — IPv6 и OSPFv3 Totally Stubby Area 101](#r19--ipv6-и-ospfv3-totally-stubby-area-101)
    - [R20 — IPv6 и OSPFv3 Normal Area 102](#r20--ipv6-и-ospfv3-normal-area-102)
  - [8. Выбор технологий](#8-выбор-технологий)
    - [8.1. Virtual Link для backbone](#81-virtual-link-для-backbone)
    - [8.2. Totally Stubby Area 101](#82-totally-stubby-area-101)
    - [8.3. Фильтрация Type 3 / Inter-Area-Prefix на Area 102](#83-фильтрация-type-3--inter-area-prefix-на-area-102)
    - [8.4. Default route для R12/R13](#84-default-route-для-r12r13)
  - [9. Проверки и результаты](#9-проверки-и-результаты)
    - [9.1. Проверка соседств и Virtual Link](#91-проверка-соседств-и-virtual-link)
    - [9.2. Проверка таблиц и LSDB](#92-проверка-таблиц-и-lsdb)
    - [9.3. Проверка связности](#93-проверка-связности)
  - [10. Диагностика возникшей ошибки OSPFv3](#10-диагностика-возникшей-ошибки-ospfv3)
  - [Финальные конфигурации маршрутизаторов](#финальные-конфигурации-маршрутизаторов)


## 1. Цель и требования

Настроить динамическую маршрутизацию OSPF в московском офисе с несколькими зонами и политиками распространения маршрутов. Реализовать одинаковую логику для IPv4 (OSPFv2) и IPv6 (OSPFv3)

## 2. Задание

1. Маршрутизаторы R14-R15 находятся в зоне 0 - backbone.
2. Маршрутизаторы R12-R13 находятся в зоне 10. Дополнительно к маршрутам должны получать маршрут по умолчанию.
3. Маршрутизатор R19 находится в зоне 101 и получает только маршрут по умолчанию.
4. Маршрутизатор R20 находится в зоне 102 и получает все маршруты, кроме маршрутов до сетей зоны 101.
5. Настройка для IPv6 повторяет логику IPv4.
6. План работы и изменения зафиксированы в документации .


## 3. Топология и зоны

```mermaid
flowchart TB
    R14["R14 · ABR\nArea 0 / 10 / 101"]
    R15["R15 · ABR\nArea 0 / 10 / 102"]
    R12["R12 · Area 10"]
    R13["R13 · Area 10"]
    R19["R19 · Area 101\nTotally Stubby"]
    R20["R20 · Area 102\nPrefix filtering"]
    V101["VLAN 101 · 10.100.1.0/24"]
    V102["VLAN 102 · 10.100.2.0/24"]
    V199["VLAN 199 · 10.100.99.0/24"]

    R14 -. "OSPFv2 + OSPFv3 Virtual Links (Area 0)" .- R15
    R14 ---|"Area 10"| R12
    R14 ---|"Area 10"| R13
    R15 ---|"Area 10"| R12
    R15 ---|"Area 10"| R13
    R12 ---|"Area 10 / VLAN 901"| R13
    R14 ---|"Area 101"| R19
    R15 ---|"Area 102"| R20
    R12 --- V101
    R12 --- V199
    R13 --- V102
```

Физического соединения R14—R15 **нет**. Магистральная зона Area 0 связана двумя независимыми логическими Virtual Link (один OSPFv2, другой OSPFv3), транзитная зона — **обычная Area 10**. 


### 3.1. Распределение зон

| Узел | Area | Функция |
|---|---|---|
| R12 | 10 | Пользовательская VLAN 101 и сеть управления VLAN 199; получение default |
| R13 | 10 | Пользовательская VLAN 102; получение default |
| R14 | 0, 10, 101 | ABR, один конец Virtual Link, default originate, ABR Totally Stubby Area 101 |
| R15 | 0, 10, 102 | ABR, второй конец Virtual Link, фильтрация маршрутов в Area 102 |
| R19 | 101 | Totally Stubby: только `0.0.0.0/0` и `::/0` из OSPF |
| R20 | 102 | Normal Area с фильтрацией префиксов Area 101 |

## 4. IPv4-адресация

### 4.1. Транзитные сети

| Соединение | Подсеть IPv4 | Интерфейс и адрес A | Интерфейс и адрес B | Area |
|---|---|---|---|---|
| R12—R14 | `10.0.0.0/30` | R12 E0/2 `10.0.0.1` | R14 E0/0 `10.0.0.2` | 10 |
| R13—R15 | `10.0.0.4/30` | R13 E0/2 `10.0.0.5` | R15 E0/0 `10.0.0.6` | 10 |
| R13—R14 | `10.0.0.8/30` | R13 E0/3 `10.0.0.9` | R14 E0/1 `10.0.0.10` | 10 |
| R12—R15 | `10.0.0.12/30` | R12 E0/3 `10.0.0.13` | R15 E0/1 `10.0.0.14` | 10 |
| R15—R20 | `10.0.0.24/30` | R15 E0/3 `10.0.0.25` | R20 E0/0 `10.0.0.26` | 102 |
| R14—R19 | `10.0.0.28/30` | R14 E0/3 `10.0.0.29` | R19 E0/0 `10.0.0.30` | 101 |
| R12—R13 через VLAN 901 | `10.0.0.92/30` | R12 E0/1 `10.0.0.93` | R13 E0/1 `10.0.0.94` | 10 |

### 4.2. LAN и Loopback0

| Устройство | Сеть / адрес | Интерфейс |
|---|---|---|
| R12 | `10.100.1.1/24` (VLAN 101) | E0/0.101 |
| R12 | `10.100.99.1/24` (VLAN 199) | E0/0.199 |
| R13 | `10.100.2.1/24` (VLAN 102) | E0/0.102 |
| R12 | `10.255.0.12/32` | Lo0 |
| R13 | `10.255.0.13/32` | Lo0 |
| R14 | `10.255.0.14/32` | Lo0 |
| R15 | `10.255.0.15/32` | Lo0 |
| R19 | `10.255.0.19/32` | Lo0 |
| R20 | `10.255.0.20/32` | Lo0 |

Loopback0 R14 и R15 объявлены в Area **0**, остальные Loopback0 — в соответствующих локальных зонах.

## 5. IPv6-адресация

Использован   диапазон `2001:DB8:1000::/48` (часть `2001:DB8::/32`).

### 5.1. Транзитные сети

| Соединение | IPv6-префикс /64 | Адрес A | Адрес B |
|---|---|---|---|
| R12—R14 | `2001:DB8:1000:1::/64` | R12 `::12` | R14 `::14` |
| R13—R15 | `2001:DB8:1000:2::/64` | R13 `::13` | R15 `::15` |
| R13—R14 | `2001:DB8:1000:3::/64` | R13 `::13` | R14 `::14` |
| R12—R15 | `2001:DB8:1000:4::/64` | R12 `::12` | R15 `::15` |
| R12—R13 | `2001:DB8:1000:5::/64` | R12 `::12` | R13 `::13` |
| R14—R19 | `2001:DB8:1000:6::/64` | R14 `::14` | R19 `::19` |
| R15—R20 | `2001:DB8:1000:7::/64` | R15 `::15` | R20 `::20` |

Сокращённые адреса `::12`, `::13` и т. п. в таблице относятся **к префиксу в том же ряду**.

### 5.2. LAN и Loopback0

| Устройство | Интерфейс | IPv6-адрес |
|---|---|---|
| R12 | E0/0.101 | `2001:DB8:1000:101::1/64` |
| R12 | E0/0.199 | `2001:DB8:1000:199::1/64` |
| R13 | E0/0.102 | `2001:DB8:1000:102::1/64` |
| R12 | Lo0 | `2001:DB8:1000:FF::12/128` |
| R13 | Lo0 | `2001:DB8:1000:FF::13/128` |
| R14 | Lo0 | `2001:DB8:1000:FF::14/128` |
| R15 | Lo0 | `2001:DB8:1000:FF::15/128` |
| R19 | Lo0 | `2001:DB8:1000:FF::19/128` |
| R20 | Lo0 | `2001:DB8:1000:FF::20/128` |

OSPFv3 Router ID остаётся **32-битным**: `10.255.0.12`, `10.255.0.13` и т. д. 

## 6. Конфигурация OSPFv2 (IPv4)

### R12 — Area 10

```cisco
router ospf 1
 router-id 10.255.0.12
 passive-interface default
 no passive-interface Ethernet0/1
 no passive-interface Ethernet0/2
 no passive-interface Ethernet0/3
 network 10.0.0.92 0.0.0.3 area 10
 network 10.0.0.0 0.0.0.3 area 10
 network 10.0.0.12 0.0.0.3 area 10
 network 10.100.1.0 0.0.0.255 area 10
 network 10.100.99.0 0.0.0.255 area 10
 network 10.255.0.12 0.0.0.0 area 10
```

### R13 — Area 10

```cisco
router ospf 1
 router-id 10.255.0.13
 passive-interface default
 no passive-interface Ethernet0/1
 no passive-interface Ethernet0/2
 no passive-interface Ethernet0/3
 network 10.0.0.92 0.0.0.3 area 10
 network 10.0.0.4 0.0.0.3 area 10
 network 10.0.0.8 0.0.0.3 area 10
 network 10.100.2.0 0.0.0.255 area 10
 network 10.255.0.13 0.0.0.0 area 10
```

### R14 — ABR Area 0 / 10 / 101

```cisco
router ospf 1
 router-id 10.255.0.14
 passive-interface default
 no passive-interface Ethernet0/0
 no passive-interface Ethernet0/1
 no passive-interface Ethernet0/3
 network 10.0.0.0 0.0.0.3 area 10
 network 10.0.0.8 0.0.0.3 area 10
 network 10.255.0.14 0.0.0.0 area 0
 network 10.0.0.28 0.0.0.3 area 101
 area 10 virtual-link 10.255.0.15
 area 101 stub no-summary
 default-information originate always
```

### R15 — ABR Area 0 / 10 / 102

```cisco
ip prefix-list BLOCK-AREA101 seq 5 deny 10.0.0.28/30
ip prefix-list BLOCK-AREA101 seq 10 deny 10.255.0.19/32
ip prefix-list BLOCK-AREA101 seq 100 permit 0.0.0.0/0 le 32
!
router ospf 1
 router-id 10.255.0.15
 passive-interface default
 no passive-interface Ethernet0/0
 no passive-interface Ethernet0/1
 no passive-interface Ethernet0/3
 network 10.0.0.4 0.0.0.3 area 10
 network 10.0.0.12 0.0.0.3 area 10
 network 10.255.0.15 0.0.0.0 area 0
 network 10.0.0.24 0.0.0.3 area 102
 area 10 virtual-link 10.255.0.14
 area 102 filter-list prefix BLOCK-AREA101 in
```

### R19 — Totally Stubby Area 101

```cisco
router ospf 1
 router-id 10.255.0.19
 passive-interface default
 no passive-interface Ethernet0/0
 network 10.0.0.28 0.0.0.3 area 101
 network 10.255.0.19 0.0.0.0 area 101
 area 101 stub
```

### R20 — Normal Area 102

```cisco
router ospf 1
 router-id 10.255.0.20
 passive-interface default
 no passive-interface Ethernet0/0
 network 10.0.0.24 0.0.0.3 area 102
 network 10.255.0.20 0.0.0.0 area 102
```

### Удаление устаревших статических маршрутов

После подтверждения OSPF-соседств удалены маршруты лабораторной №1:

```cisco
! R12
no ip route 10.100.2.0 255.255.255.0 10.0.0.94

! R13
no ip route 10.100.1.0 255.255.255.0 10.0.0.93
no ip route 10.100.99.0 255.255.255.0 10.0.0.93
```

После удаления маршруты к этим VLAN стали `O` (Intra-Area), AD 110, стоимость 20. Проверки связности прошли успешно.

## 7. Конфигурация IPv6 и OSPFv3

Режим IOS: `ipv6 router ospf 1` и включение OSPFv3 непосредственно на интерфейсах командой `ipv6 ospf 1 area <N>`.

**Порядок настройки:** сначала добавить IPv6 и активировать OSPFv3 на интерфейсе; затем убедиться, что на транзитных интерфейсах снят пассивный режим (`no passive-interface`). В ходе лабораторной пассивность на R19/R20 привела к отсутствию соседств и была исправлена повторным применением команды.

### R12 — IPv6 и OSPFv3 Area 10

```cisco
ipv6 unicast-routing
!
interface Ethernet0/0.101
 ipv6 address 2001:DB8:1000:101::1/64
 ipv6 ospf 1 area 10
interface Ethernet0/0.199
 ipv6 address 2001:DB8:1000:199::1/64
 ipv6 ospf 1 area 10
interface Ethernet0/1
 ipv6 address 2001:DB8:1000:5::12/64
 ipv6 ospf 1 area 10
interface Ethernet0/2
 ipv6 address 2001:DB8:1000:1::12/64
 ipv6 ospf 1 area 10
interface Ethernet0/3
 ipv6 address 2001:DB8:1000:4::12/64
 ipv6 ospf 1 area 10
interface Loopback0
 ipv6 address 2001:DB8:1000:FF::12/128
 ipv6 ospf 1 area 10
!
ipv6 router ospf 1
 router-id 10.255.0.12
 passive-interface default
 no passive-interface Ethernet0/1
 no passive-interface Ethernet0/2
 no passive-interface Ethernet0/3
```

### R13 — IPv6 и OSPFv3 Area 10

```cisco
ipv6 unicast-routing
!
interface Ethernet0/0.102
 ipv6 address 2001:DB8:1000:102::1/64
 ipv6 ospf 1 area 10
interface Ethernet0/1
 ipv6 address 2001:DB8:1000:5::13/64
 ipv6 ospf 1 area 10
interface Ethernet0/2
 ipv6 address 2001:DB8:1000:2::13/64
 ipv6 ospf 1 area 10
interface Ethernet0/3
 ipv6 address 2001:DB8:1000:3::13/64
 ipv6 ospf 1 area 10
interface Loopback0
 ipv6 address 2001:DB8:1000:FF::13/128
 ipv6 ospf 1 area 10
!
ipv6 router ospf 1
 router-id 10.255.0.13
 passive-interface default
 no passive-interface Ethernet0/1
 no passive-interface Ethernet0/2
 no passive-interface Ethernet0/3
```

### R14 — IPv6 и OSPFv3 Area 0 / 10 / 101

```cisco
ipv6 unicast-routing
!
interface Ethernet0/0
 ipv6 address 2001:DB8:1000:1::14/64
 ipv6 ospf 1 area 10
interface Ethernet0/1
 ipv6 address 2001:DB8:1000:3::14/64
 ipv6 ospf 1 area 10
interface Ethernet0/3
 ipv6 address 2001:DB8:1000:6::14/64
 ipv6 ospf 1 area 101
interface Loopback0
 ipv6 address 2001:DB8:1000:FF::14/128
 ipv6 ospf 1 area 0
!
ipv6 router ospf 1
 router-id 10.255.0.14
 passive-interface default
 no passive-interface Ethernet0/0
 no passive-interface Ethernet0/1
 no passive-interface Ethernet0/3
 area 10 virtual-link 10.255.0.15
 area 101 stub no-summary
 default-information originate always metric 10
```

### R15 — IPv6 и OSPFv3 Area 0 / 10 / 102

```cisco
ipv6 unicast-routing
!
ipv6 prefix-list BLOCK-AREA101-V6 seq 5 deny 2001:DB8:1000:6::/64
ipv6 prefix-list BLOCK-AREA101-V6 seq 10 deny 2001:DB8:1000:FF::19/128
ipv6 prefix-list BLOCK-AREA101-V6 seq 100 permit ::/0 le 128
!
interface Ethernet0/0
 ipv6 address 2001:DB8:1000:2::15/64
 ipv6 ospf 1 area 10
interface Ethernet0/1
 ipv6 address 2001:DB8:1000:4::15/64
 ipv6 ospf 1 area 10
interface Ethernet0/3
 ipv6 address 2001:DB8:1000:7::15/64
 ipv6 ospf 1 area 102
interface Loopback0
 ipv6 address 2001:DB8:1000:FF::15/128
 ipv6 ospf 1 area 0
!
ipv6 router ospf 1
 router-id 10.255.0.15
 passive-interface default
 no passive-interface Ethernet0/0
 no passive-interface Ethernet0/1
 no passive-interface Ethernet0/3
 area 10 virtual-link 10.255.0.14
 area 102 filter-list prefix BLOCK-AREA101-V6 in
```

### R19 — IPv6 и OSPFv3 Totally Stubby Area 101

```cisco
ipv6 unicast-routing
!
interface Ethernet0/0
 ipv6 address 2001:DB8:1000:6::19/64
 ipv6 ospf 1 area 101
interface Loopback0
 ipv6 address 2001:DB8:1000:FF::19/128
 ipv6 ospf 1 area 101
!
ipv6 router ospf 1
 router-id 10.255.0.19
 passive-interface default
 no passive-interface Ethernet0/0
 area 101 stub
```

### R20 — IPv6 и OSPFv3 Normal Area 102

```cisco
ipv6 unicast-routing
!
interface Ethernet0/0
 ipv6 address 2001:DB8:1000:7::20/64
 ipv6 ospf 1 area 102
interface Loopback0
 ipv6 address 2001:DB8:1000:FF::20/128
 ipv6 ospf 1 area 102
!
ipv6 router ospf 1
 router-id 10.255.0.20
 passive-interface default
 no passive-interface Ethernet0/0
```

## 8. Выбор технологий

### 8.1. Virtual Link для backbone

В двух вариантах OSPF выполнены команды на ABR:

```cisco
! R14
router ospf 1
 area 10 virtual-link 10.255.0.15
ipv6 router ospf 1
 area 10 virtual-link 10.255.0.15

! R15
router ospf 1
 area 10 virtual-link 10.255.0.14
ipv6 router ospf 1
 area 10 virtual-link 10.255.0.14
```

Работает через существующие физические пути Area 10, без прямого линка R14—R15. 

### 8.2. Totally Stubby Area 101

- На ABR **R14**: `area 101 stub no-summary` в соответствующих OSPFv2 и OSPFv3 процессах.
- На **R19**: `area 101 stub` в обоих процессах.

ABR не передаёт отдельные межзональные префиксы в Area 101, а автоматически объявляет default. В результате R19 получает:

```text
IPv4: O*IA 0.0.0.0/0 [110/11] via 10.0.0.29
IPv6: OI   ::/0    [110/11] via FE80::A8BB:CCFF:FE00:E030, Ethernet0/0
```

### 8.3. Фильтрация Type 3 / Inter-Area-Prefix на Area 102

На ABR R15 используются отдельные IPv4 и IPv6 prefix-list:

| Семейство | Запрещённый префикс | Назначение |
|---|---|---|
| IPv4 | `10.0.0.28/30` | Линк R14—R19 |
| IPv4 | `10.255.0.19/32` | Loopback0 R19 |
| IPv6 | `2001:DB8:1000:6::/64` | Линк R14—R19 |
| IPv6 | `2001:DB8:1000:FF::19/128` | Loopback0 R19 |


### 8.4. Default route для R12/R13

- OSPFv2, R14: `default-information originate always` → `O*E2 0.0.0.0/0`, метрика 1.
- OSPFv3, R14: `default-information originate always metric 10` → `OE2 ::/0`, метрика 10.


## 9. Проверки и результаты

### 9.1. Проверка соседств и Virtual Link

```cisco
show ip ospf neighbor
show ip ospf virtual-links
show ip ospf
show ipv6 ospf neighbor
show ipv6 ospf virtual-links
show ipv6 ospf
```

**Фактически проверено:** все соседства Area 10/101/102 устанавливались в `FULL`; оба Virtual Link R14—R15 имели состояние `Up / FULL`. Финальные соседства OSPFv3 R19—R14 и R20—R15 — `FULL`.

### 9.2. Проверка таблиц и LSDB

```cisco
show ip route ospf
show ip ospf database summary
show ip ospf database external
show ipv6 route ospf
show ipv6 ospf database inter-area prefix
show ipv6 ospf database external
```

| Устройство | Проверка | Фактический результат |
|---|---|---|
| R12 | IPv4 default | `O*E2 0.0.0.0/0`, next-hop `10.0.0.2` |
| R13 | IPv4 default | `O*E2 0.0.0.0/0`, next-hop `10.0.0.10` |
| R12 | IPv6 default | `OE2 ::/0 [110/10]`, next-hop R14 link-local на E0/2 |
| R13 | IPv6 default | `OE2 ::/0 [110/10]`, next-hop R14 link-local на E0/3 |
| R19 | IPv4 OSPF RIB | Только `O*IA 0.0.0.0/0` |
| R19 | IPv6 OSPF RIB | Только `OI ::/0` |
| R20 | IPv4 Area 101 | Нет отдельных маршрутов `10.0.0.28/30` и `10.255.0.19/32` |
| R20 | IPv6 Area 101 | Нет отдельных маршрутов `2001:DB8:1000:6::/64` и `2001:DB8:1000:FF::19/128` |


### 9.3. Проверка связности

| Тест | Результат |
|---|---|
| R12 → R13 IPv4 Loopback | ICMP 5/5 |
| R19 ↔ R20, IPv4, до фильтров | ICMP 5/5 в обе стороны |
| R19 → R20, IPv4, с Totally Stubby | ICMP 5/5 через default R14 |
| R12 → шлюз VLAN 102, IPv4 (`source 10.100.1.1`) | ICMP 5/5 |
| R13 → шлюз VLAN 101, IPv4 (`source 10.100.2.1`) | ICMP 5/5 |
| VPC1 → IPv4 шлюз VLAN 102 | ICMP 5/5 |
| VPC7 → IPv4 шлюз VLAN 101 | ICMP 5/5 |
| IPv6: пять соседних линков Area 10 | ICMP 5/5 каждый |
| R19 ↔ R20, IPv6, до фильтров | ICMP 5/5 |
| R19 → R20, IPv6, с Totally Stubby | ICMP 5/5 через default R14 |
| R20 → R19, IPv6, после фильтрации и **до** default | Нет маршрута — ожидаемо |
| R20 → R19, IPv6, **после** default | ICMP 5/5 — ожидаемо |
| R12 → IPv6 шлюз VLAN 102 | ICMP 5/5 |
| R13 → IPv6 шлюзы VLAN 101 и 199 | ICMP 5/5 |

## 10. Диагностика возникшей ошибки OSPFv3

При включении Area 101/102 первые попытки сформировать OSPFv3-соседства R14—R19 и R15—R20 не удались. При этом IPv6 ICMP между напрямую подключёнными интерфейсами проходил 5/5.

Диагностический вывод с R19/R20:

```text
show ipv6 ospf interface Ethernet0/0
No Hellos (Passive interface)
Neighbor Count is 0, Adjacent neighbor count is 0
```

Проблема была в том, что Ethernet0/0 фактически оставался пассивным для OSPFv3. После повторного применения на R19 и R20:

```cisco
ipv6 router ospf 1
 no passive-interface Ethernet0/0
```
соседства сформировались, маршруты появились, межзональная связность IPv6 заработала. 


## Финальные конфигурации маршрутизаторов


| Маршрутизатор | Конфигурация | Зоны OSPFv2/OSPFv3 |
|---|---|---|
| R12 | [`configs/R12.txt`](configs/R12.txt) | 10 |
| R13 | [`configs/R13.txt`](configs/R13.txt) | 10 |
| R14 | [`configs/R14.txt`](configs/R14.txt) | 0 / 10 / 101 |
| R15 | [`configs/R15.txt`](configs/R15.txt) | 0 / 10 / 102 |
| R19 | [`configs/R19.txt`](configs/R19.txt) | 101 |
| R20 | [`configs/R20.txt`](configs/R20.txt) | 102 |

