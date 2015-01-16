Time helper

````java
/*   JAVA  */
public class com.melphin.helper.Time;
/*    C#   */
public static class com.melphin.helper.hTime;
````

Содержит часто используемые временные константы. Все значения констант в миллисекундах.

* ONE_MILLISECOND
* ONE_SECOND
* ONE_MINUTE
* ONE_HOUR
* ONE_DAY
* ONE_WEEK
* ONE_MONTH
* ONE_YEAR

Для получения определенного времени можно использовать следующий подход
````java
long time_delay;
time_delay = 10 * Time.ONE_SECOND;
//или
time_delay = Time.seconds_ms(10);
//результат будет одинаковый

//для получения значения времени в секундах а не в миллисекундах
time_delay = Time.seconds_sec(10);
````

Можно использовать задание времени через строки.
````java
long time_delay;
//для получения значения в миллисекундах
time_delay = Time.parse_ms("5 days 3 hours 28 minutes 44 seconds 11 msec");

//для получения значения в секундах
time_delay = Time.parse_sec("5 days 3 hours 28 minutes 44 seconds 11 msec");
````
В текстовом значении могут указываться значения как через пробел так и слитно. Можно использовать любые другие разделители на любой вкус.
Все префиксы которые поддерживает парсер можно посмотреть в константах класса начинающихся на PREFIX_

Числа могут указывываться как в циферном варианте так и в текстовом. Доступные текстовые значения можно посмотреть в константах класса начинающихся на TEXT_VALUE_

Так же из значения в миллисекундах можно получить количество секунд, дней и тд.
````java
long full_days = Time.days_in(Time.parse_ms("4years and 3weeks"));
````