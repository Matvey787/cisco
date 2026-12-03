# Работа 7. Разделение сети на VLAN

![Схема сети с VLAN STAFF и STUDENTS](imgs/image.png)

[Проект Packet Tracer](task7.pkt)

Сеть разделена на две VLAN. Для STAFF нужно не менее 30 адресов устройств, для STUDENTS — не менее 60. Выбранные подсети дают соответственно 30 и 62 доступных адреса.

| VLAN | Подсеть | Шлюз |
|---|---|---|
| 10 — STAFF | 192.168.1.32/27 | 192.168.1.33 |
| 20 — STUDENTS | 192.168.1.64/26 | 192.168.1.65 |

## Адреса конечных устройств

Устройства на схеме не имеют подписанных IP-адресов. Задаём для них статические адреса в соответствующих подсетях.

| ПК | VLAN | IP-адрес | Маска | Шлюз |
|---|---:|---|---|---|
| PC0 | 10 | 192.168.1.34 | 255.255.255.224 | 192.168.1.33 |
| PC1 | 10 | 192.168.1.35 | 255.255.255.224 | 192.168.1.33 |
| PC2 | 20 | 192.168.1.66 | 255.255.255.192 | 192.168.1.65 |
| PC3 | 20 | 192.168.1.67 | 255.255.255.192 | 192.168.1.65 |

Для каждого ПК открыть **Desktop → IP Configuration → Static** и указать значения из таблицы.

## Switch0 — создать VLAN и назначить порты

Создаём VLAN 10 для PC0 и PC1, VLAN 20 для PC2 и PC3. Fa0/5 переводим в trunk, чтобы по одному кабелю передавать обе VLAN на Router0.

```text
enable
configure terminal
vlan 10
 name STAFF
 exit
vlan 20
 name STUDENTS
 exit
interface range fa0/1-2
 switchport mode access
 switchport access vlan 10
 exit
interface range fa0/3-4
 switchport mode access
 switchport access vlan 20
 exit
interface fa0/5
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 exit
end
write memory
```

## Router0 — настроить шлюзы VLAN

Создаём на физическом интерфейсе G0/0 два подынтерфейса. Каждый подынтерфейс принимает трафик своей VLAN и служит шлюзом для её устройств.

```text
enable
configure terminal
interface g0/0
 no shutdown
 exit
interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.1.33 255.255.255.224
 exit
interface g0/0.20
 encapsulation dot1Q 20
 ip address 192.168.1.65 255.255.255.192
 exit
end
write memory
```

## Проверить настройки и связь

На Switch0 проверяем, что порты ПК попали в нужные VLAN и trunk разрешает обе VLAN.

```text
show vlan brief
show interfaces trunk
```

На Router0 проверяем адреса подынтерфейсов и маршруты к обеим подсетям.

```text
show ip interface brief
show ip route
```

С каждого ПК выполнить ping до своего шлюза и до остальных ПК. Все четыре устройства должны обмениваться пакетами, в том числе между VLAN, через Router0.

```text
ping <IP-адрес шлюза>
ping <IP-адрес другого ПК>
```
