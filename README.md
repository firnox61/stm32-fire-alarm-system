# Yangın Algılama ve Alarm Kontrol Sistemi

## Proje amacı

STM32F401RE için hazırlanan bu HAL uygulaması, duman ve sıcaklık sensörlerinden ADC ile alınan verileri değerlendirir. Sistem durumunu UART üzerinden bildirir ve alarm çıkışlarını GPIO ile kontrol eder.

## Kart ve çevre birimleri

| İşlev | STM32 bağlantısı |
|---|---|
| Duman sensörü ADC girişi | PA0 / ADC1_IN0 |
| Sıcaklık sensörü ADC girişi | PA1 / ADC1_IN1 |
| Alarm LED’i | PA5 |
| Buzzer | PB0 |
| Sıfırlama butonu | PC13 / EXTI |
| UART | USART2, 115200 baud |
| Ölçüm zamanlayıcısı | TIM2, 1 Hz |

## Ölçüm ve eşikler

ADC 12 bit çözünürlükte çalışır. Örnek eşik değerleri `SMOKE_THRESHOLD` ve `TEMP_THRESHOLD` sabitleriyle tanımlanmıştır. Sensör ölçümleri 50–4045 aralığının dışındaysa geçersiz kabul edilir.

Her saniye duman ve sıcaklık kanalları okunur. Sensörlerden biri eşiği art arda üç ölçümde aşarsa alarm oluşturulur.

## Sistem durumları

- **NORMAL:** Eşik aşımı yoktur; LED ve buzzer kapalıdır.
- **ALARM:** Eşik üç ardışık ölçümde aşılmıştır; alarm kilitlenir, LED ve buzzer açılır.
- **FAULT:** ADC okuması başarısızdır veya sensör değeri geçersizdir; LED yanar, buzzer kapalıdır.

Alarm, PC13 butonuyla sıfırlanabilir. Eşik koşulu devam ediyorsa alarm sıfırlanmaz. Ölçümler geçersizse sistem Fault durumunda kalır.

## UART çıktısı

USART2 üzerinden saniyede bir duman ADC değeri, sıcaklık ADC değeri ve sistem durumu gönderilir.

## Simülasyon

`SIMULATION_MODE` etkin olduğunda firmware örnek ADC değerleri üretir: normal değerler, alarm eşiğini aşan değerler ve geçersiz sensör değeri. Gerçek sensör kullanıldığında bu mod kapatılarak ADC okumaları kullanılır.

## Proje oluşturma

Proje STM32CubeMX ile NUCLEO-F401RE hedeflenerek oluşturulmuştur. Kaynak kodu STM32 HAL kullanır; çevre birimi ayarları `.ioc` dosyasında saklanır.

## Eşik değerleri ve simülasyon senaryosu

ADC 12 bit çözünürlüktedir ve ham ölçüm aralığı 0–4095'tir.
Örnek duman ve sıcaklık eşikleri ayrı ayrı 2500 ADC sayımıdır.
50'nin altındaki veya 4045'in üzerindeki sensör değerleri geçersiz kabul edilir.
Bu değerler örnek eşiklerdir; gerçek sensör kullanıldığında sensörün karakteristiğine göre kalibre edilmelidir.

SIMULATION_MODE etkin olduğunda firmware şu sırayı tekrarlar:
1. İki normal ölçüm: duman 1200, sıcaklık 1500.
2. Üç yüksek duman ölçümü: duman 2700, sıcaklık 1500. Üçüncü ardışık ölçümde ALARM oluşur.
3. Bir geçersiz ölçüm: duman 0, sıcaklık 1500. Sistem FAULT durumuna geçer.

## Derleme ve doğrulama

Proje STM32CubeMX ile üretilmiştir ve STM32CubeIDE for Visual Studio Code ile CMake kullanılarak derlenebilir. Derleme sonucu ELF dosyası oluşturulur. Fiziksel kart bulunmadığından LED, buzzer, buton ve UART davranışı donanım üzerinde doğrulanmamıştır.