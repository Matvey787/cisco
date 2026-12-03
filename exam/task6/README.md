# Работа 6. IPv6-маршрутизация между сетями

![Условие задания](imgs/image.png)

[Проект Packet Tracer](task6.pkt)

Требуется обеспечить IPv6-связь по цепочке PC1 — R0 — R1 — R2 — PC2. Для адресации используем только диапазон `2001:db8:1::/62`. Разобьём его на четыре подсети /64.

| Сегмент | IPv6-подсеть | Адреса интерфейсов |
|---|---|---|
| PC1 — R0 | 2001:db8:1:0::/64 | R0 G0/0: 2001:db8:1:0::1, PC1: 2001:db8:1:0::2 |
| R0 — R1 | 2001:db8:1:1::/64 | R0 G0/1: 2001:db8:1:1::1, R1 G0/0: 2001:db8:1:1::2 |
| R1 — R2 | 2001:db8:1:2::/64 | R1 G0/1: 2001:db8:1:2::1, R2 G0/0: 2001:db8:1:2::2 |
| R2 — PC2 | 2001:db8:1:3::/64 | R2 G0/1: 2001:db8:1:3::1, PC2: 2001:db8:1:3::2 |

Адреса интерфейсов роутеров указаны для примера этой адресной схемы. Если в проекте Packet Tracer используются другие порты, укажите адреса на фактически подключённых интерфейсах.

## Включить IPv6-маршрутизацию

На каждом роутере разрешаем пересылку IPv6-пакетов и включаем интерфейсы. Пример для R0.

```text
enable
configure terminal
ipv6 unicast-routing
interface g0/0
 ipv6 address 2001:db8:1:0::1/64
 no shutdown
 exit
interface g0/1
 ipv6 address 2001:db8:1:1::1/64
 no shutdown
 exit
end
write memory
```

На R1 задаём адреса двух средних подсетей.

```text
enable
configure terminal
ipv6 unicast-routing
interface g0/0
 ipv6 address 2001:db8:1:1::2/64
 no shutdown
 exit
interface g0/1
 ipv6 address 2001:db8:1:2::1/64
 no shutdown
 exit
end
write memory
```

На R2 задаём адреса линии к R1 и сети PC2.

```text
enable
configure terminal
ipv6 unicast-routing
interface g0/0
 ipv6 address 2001:db8:1:2::2/64
 no shutdown
 exit
interface g0/1
 ipv6 address 2001:db8:1:3::1/64
 no shutdown
 exit
end
write memory
```

## Добавить статические маршруты

Каждый роутер должен знать удалённые сети. На R0 направляем трафик к трём удалённым подсетям через R1.

```text
configure terminal
ipv6 route 2001:db8:1:2::/64 2001:db8:1:1::2
ipv6 route 2001:db8:1:3::/64 2001:db8:1:1::2
end
write memory
```

На R1 добавляем маршруты к крайним сетям через соседние роутеры.

```text
configure terminal
ipv6 route 2001:db8:1:0::/64 2001:db8:1:1::1
ipv6 route 2001:db8:1:3::/64 2001:db8:1:2::2
end
write memory
```

На R2 направляем трафик к трём удалённым подсетям через R1.

```text
configure terminal
ipv6 route 2001:db8:1:0::/64 2001:db8:1:2::1
ipv6 route 2001:db8:1:1::/64 2001:db8:1:2::1
end
write memory
```

## Настроить конечные устройства и проверить связь

На PC1 задать IPv6-адрес `2001:db8:1:0::2/64`, шлюз `2001:db8:1:0::1`. На PC2 задать IPv6-адрес `2001:db8:1:3::2/64`, шлюз `2001:db8:1:3::1`.

Проверяем таблицы маршрутизации и связь с одного ПК до другого.

```text
show ipv6 route
```

С PC1:

```text
ping 2001:db8:1:3::2
```

С PC2:

```text
ping 2001:db8:1:0::2
```
