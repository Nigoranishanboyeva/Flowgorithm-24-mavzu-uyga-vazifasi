# Flowgorithm-24-mavzu-uyga-vazifasi
# Flowgorithm — 24-dars uy vazifasi

**Bajardi:** Nishanboyeva  
**Mavzu:** Chiziqli algoritmlar

[Nishanboyeva_24.zip](./Nishanboyeva_24.zip) — 4 ta Flowgorithm dasturi va Word javoblari. Konsol skrinshotlari quyidagi jadvallarda berilgan.

## 1-topshiriq. Tartibni tiklang

| Blok | Tartib raqami |
|---|---:|
| `Output "Yuza: " & s` | 5 |
| `Input a` | 2 |
| `Declare a, b, s: Real` | 1 |
| `s = a * b` | 4 |
| `Input b` | 3 |

## 2-topshiriq. Formulalarni Flowgorithm’da yozish

| Matematik formula | Assign bloki |
|---|---|
| P = 2(a + b) | `P = 2 * (a + b)` |
| S = a² | `S = a * a` |
| v = s : t | `v = s / t` |
| O‘rtacha = (a + b + c) : 3 | `urtacha = (a + b + c) / 3` |
| F = C · 9 : 5 + 32 | `F = C * 9 / 5 + 32` |
| 15% chegirmadan keyingi narx | `yangiNarx = narx * 0.85` |

## 3-topshiriq. Kvadrat

**Dastur fayli:** `Nishanboyeva_24_1.fprg`

| Tomon | Kutilgan yuza | Kutilgan perimetr | Konsol skrinshoti |
|---:|---:|---:|---|
| 6 | 36 | 24 | [1-sinov](./Nishanboyeva_24_1_test1.png) |
| 2.5 | 6.25 | 10 | [2-sinov](./Nishanboyeva_24_1_test2.png) |
| 10 | 100 | 40 | [3-sinov](./Nishanboyeva_24_1_test3.png) |

Tomon `Real` turida bo‘ladi, chunki 2.5 kabi kasr sonlar ham kiritiladi.

## 4-topshiriq. Sekundlar

**Dastur fayli:** `Nishanboyeva_24_2.fprg`

| Jami sekund | Kutilgan natija | Konsol skrinshoti |
|---:|---|---|
| 3725 | 1 soat 2 daqiqa 5 sekund | [1-sinov](./Nishanboyeva_24_2_test1.png) |
| 7384 | 2 soat 3 daqiqa 4 sekund | [2-sinov](./Nishanboyeva_24_2_test2.png) |
| 59 | 0 soat 0 daqiqa 59 sekund | [3-sinov](./Nishanboyeva_24_2_test3.png) |

Soat, daqiqa va sekund butun birliklarda hisoblanadi, shuning uchun `Integer` ishlatiladi. `/` bo‘lishni bajaradi, `Integer` o‘zgaruvchisiga yozilganda kasr qismi tushib qoladi. `%` bo‘lishdan qolgan qoldiqni beradi. Masalan, `3725 % 3600 = 125`.

## 5-topshiriq. Qaytim

**Dastur fayli:** `Nishanboyeva_24_3.fprg`

| Narx | Berilgan pul | Kutilgan qaytim | Konsol skrinshoti |
|---:|---:|---|---|
| 37 500 | 50 000 | 12 500 so‘m = 12 ta minglik va 500 so‘m | [1-sinov](./Nishanboyeva_24_3_test1.png) |
| 18 200 | 20 000 | 1 800 so‘m = 1 ta minglik va 800 so‘m | [2-sinov](./Nishanboyeva_24_3_test2.png) |
| 9 999 | 10 000 | 1 so‘m = 0 ta minglik va 1 so‘m | [3-sinov](./Nishanboyeva_24_3_test3.png) |

Berilgan pul narxdan kam bo‘lsa, qaytim manfiy chiqadi. Buni `If/Else` darsida shart qo‘shib tuzatamiz. Pul yetmasa, dastur «Pul yetarli emas» deb chiqaradi.

## 6-topshiriq. Ijrochi jadvali

| Qadam | a | b |
|---|---:|---:|
| `a = 4` | 4 | Qiymat berilmagan |
| `b = a * 3` | 4 | 12 |
| `a = b - a` | 8 | 12 |
| `b = a + b * 2` | 8 | 32 |

Konsolda `8 32` chiqadi. Oxirgi hisobda avval `12 * 2 = 24`, keyin `8 + 24 = 32` bajariladi.

## 7-topshiriq. Xato-detektiv

**Dastur fayli:** `Nishanboyeva_24_4.fprg`

| Xato yozilgan blok | Xato turi | To‘g‘ri variant |
|---|---|---|
| `urtacha = a + b + c / 3` | Mantiqiy | `urtacha = (a + b + c) / 3` |
| `p = 2(a + b)` | Sintaksis | `p = 2 * (a + b)` |
| `Output s`, keyin `s = a * b` | Tartib | Avval `s = a * b`, keyin `Output s` |
| `m = km * 100` | Mantiqiy | `m = km * 1000` |

**Sinov:** 5, 4 va 3 kiritilganda kutilgan natija `(5 + 4 + 3) / 3 = 4`. [Konsol skrinshoti](./Nishanboyeva_24_4_test1.png)
