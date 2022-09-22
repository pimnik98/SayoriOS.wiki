### Запуск в Oracle VM Virtual Box
***
1. Скачайте последний `стабильный` образ ядра
2. Запустите Oracle VM Virtual Box и нажмите кнопку Создать

![Шаг 1](https://github.com/pimnik98/SayoriOS/blob/c9d1be689fec6fc6188e618c743b6ce53efdfec1/screens/vm/Oracle%20VM%20Virtual%20Box/1.png)

3. Переключитесь в подробный режим, а не экспертный. Если у вас такой же экран, как и ниже, то вы в подробном режиме.
4. Укажите удобное имя вашей виртуальной машины и путь её размещения и нажмите далее.
В качестве примера используется `SayoriOS`
5. Тип установите `Other` и версия `Other/Unknown`

![Шаг 2](https://github.com/pimnik98/SayoriOS/blob/c9d1be689fec6fc6188e618c743b6ce53efdfec1/screens/vm/Oracle%20VM%20Virtual%20Box/2.png)

6. Выберите количество оперативной памяти, которая будет выделена виртуальной машине.
Можно оставить рекомендованное `64 МБ`, но мы рекомендуем выделять с запасом `256 МБ`.

![Шаг 3](https://github.com/pimnik98/SayoriOS/blob/c9d1be689fec6fc6188e618c743b6ce53efdfec1/screens/vm/Oracle%20VM%20Virtual%20Box/3.png)

7. Выбираем жесткий диск, рекомендуем создать новый.

![Шаг 4](https://github.com/pimnik98/SayoriOS/blob/c9d1be689fec6fc6188e618c743b6ce53efdfec1/screens/vm/Oracle%20VM%20Virtual%20Box/4.png)

8. Выбираем удобный для вас формат файла жесткого диска, мы рекомендуем `VHD (Virtual Hard Disk)`

![Шаг 5](https://github.com/pimnik98/SayoriOS/blob/c9d1be689fec6fc6188e618c743b6ce53efdfec1/screens/vm/Oracle%20VM%20Virtual%20Box/5.png)

9. Выбираем `динамический`, так он не будет занимать место, пока оно не используется.

![Шаг 6](https://github.com/pimnik98/SayoriOS/blob/c9d1be689fec6fc6188e618c743b6ce53efdfec1/screens/vm/Oracle%20VM%20Virtual%20Box/6.png)

10. Теперь указываем размер жесткого диска, можно на любой цвет и вкус. `2 гб` будет вполне достаточно.

![Шаг 7](https://github.com/pimnik98/SayoriOS/blob/c9d1be689fec6fc6188e618c743b6ce53efdfec1/screens/vm/Oracle%20VM%20Virtual%20Box/7.png)

11. После создания виртуальной машины, не запускаем а идем в настройки.

![Шаг 8](https://github.com/pimnik98/SayoriOS/blob/c9d1be689fec6fc6188e618c743b6ce53efdfec1/screens/vm/Oracle%20VM%20Virtual%20Box/8.png)

12. Применяем следующие настройки:
> `Система` > `Материнская плата` > `Дополнительные возможности` > `Включить I/O APIC`

> `Система` > `Материнская плата` > `Дополнительные возможности` > `Часы в системе UTC`

_без отметки **Nested Paging** - ядро работает очень медленно_

> `Система` > `Ускорение` > `Аппаратная виртуализация` > `Включить Nested Paging`

> `Дисплей` > `Экран` > `Видеопамять` > `Ставим 128 МБ`

> `Дисплей` > `Экран` > `Ускорение` > `Включить 3D-ускорение`

> `Носители` > `Диск` > `Дисковод` > `Оптический привод` . `Выбираем файл с ядром`

> `Сеть` > `Адаптер 1` > `Тип адаптера` > `Паравиртуальная сеть virtio-net`

_для получение логов от операционной системы_

> `COM-порты` > `Порт 1` > `Включить последовательный порт`

> `COM-порты` > `Порт 1` > `Режим порта` > `Перенаправить в файл`

> `COM-порты` > `Порт 1` > `Путь/адрес` > `Путь к файлу` _(если его нет, то он будет создан)_

![Шаг 9](https://github.com/pimnik98/SayoriOS/blob/c9d1be689fec6fc6188e618c743b6ce53efdfec1/screens/vm/Oracle%20VM%20Virtual%20Box/9.png)

![Шаг 10](https://github.com/pimnik98/SayoriOS/blob/c9d1be689fec6fc6188e618c743b6ce53efdfec1/screens/vm/Oracle%20VM%20Virtual%20Box/10.png)

![Шаг 11](https://github.com/pimnik98/SayoriOS/blob/c9d1be689fec6fc6188e618c743b6ce53efdfec1/screens/vm/Oracle%20VM%20Virtual%20Box/11.png)

![Шаг 12](https://github.com/pimnik98/SayoriOS/blob/c9d1be689fec6fc6188e618c743b6ce53efdfec1/screens/vm/Oracle%20VM%20Virtual%20Box/12.png)

![Шаг 13](https://github.com/pimnik98/SayoriOS/blob/c9d1be689fec6fc6188e618c743b6ce53efdfec1/screens/vm/Oracle%20VM%20Virtual%20Box/13.png)

13. Нажимаем `ОК` и запускаем виртуальную машину.