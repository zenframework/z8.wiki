# Установка СУБД PostgreSQL

Для работы с проектом Z8 необходимо установить и настроить СУБД PostgreSQL. 

Для скачивания установочного архива переходим по ссылке https://www.postgresql.org/download/ 
Выбираем архив в соответствии с используемой операционной системой. В данном случае рассматривается установка для Windows. 
Для проекта Z8 рекомендуется использовать 10 версию.

![](https://sun1-86.userapi.com/mj2Gz1I1SCjtzkov5MpoIjr5jgRZAW9f6F2MaQ/cznMif3-2CE.jpg)

![](https://sun1-98.userapi.com/JuVaHEcd_iR_IfCqoI9CY9Ho4ZPSMirvqV6ooQ/57fD5Uz8AT0.jpg)


Установка проста, однако необходимо запомнить порт (по умолчанию 5432) и пароль для дальнейшего входа в администрирования БД.

![](https://sun1-84.userapi.com/5iHF3N-_E_y8g2TynTJ_NTpOKmJj_73bgRUmlA/dxwI5zS1z5s.jpg)


Для настройки и администрирования БД запускаем pgAdmin (открывается web-интерфейс в браузере):

![](https://sun1-99.userapi.com/I6Wmw4lGx1qtk6t1MsGEOPzG6VUFoT7NTrhllQ/ISOISMe6DsI.jpg)


Далее создаём пользователя в Login\GroupRole

![](https://sun1-98.userapi.com/0Pt41xPTNtItOjk-5O3kY-FLasXokaK80FoFvg/BqGKwYIxMss.jpg)

Указываем следующие данные:
1.	Name-z8
2.	Во вкладке Definition укажите свой пароль (в учебных целях рекомендовано z8).
3.	В Privileges-> Can login?- поставьте Yes
![](https://sun1-19.userapi.com/uH5bsPYMw5qVqaWOhkKsPNMpm_zm94x0HZiJ2w/NNqKRfvUq1k.jpg)

Также создаем БД в Databases

![](https://sun1-27.userapi.com/ECLCmA-Uod-P0Wa3gHD4nr3IvW4vV5QHYiPFRw/kK1NKzpgXTE.jpg)

Имя указываем,например: z8-template, а owner:z8(ваш раннее созданный пользователь).
![](https://sun1-30.userapi.com/NPE5aoFOIvyqwPn59dA0ptEg6lFLUVWY-Ix1GA/cxFlrFKiDrY.jpg)

Работа в pgAdmin 4 на этом завершается. 

![](https://sun1-22.userapi.com/wnUoM5ShU0ysXhHBmYW8bYSkudfqhiYS8ebejg/txTC0nj0tHI.jpg)
Далее переходим в Eclipse и в проекте находим файл z8-template-> project.xml.Вносим в подчеркнутые поля следующие данные:
1.	application.database.user- ранее созданного пользователя в БД
2.	application.database.password- пароль у пользователя
3.	application.database.connection- указываем наш выбранный порт для БД в формате: jdbc:postgresql://localhost:<ваш порт>/<БД>
 ![](https://sun1-22.userapi.com/wnUoM5ShU0ysXhHBmYW8bYSkudfqhiYS8ebejg/txTC0nj0tHI.jpg)
После этого запустить build.xml, как указано на скриншоте:
![](https://sun1-90.userapi.com/n7OsWbKLsGERQJ0xRnKk_OHN--2BCFT1XeSAsg/9hxco0QyeQQ.jpg)

Если всё настроено корректно, то при открытии в браузере адреса _localhost:9080 _будет открыто следующее окно:
![](https://sun1-84.userapi.com/kal9Sf8KqUMKpJKx1rjiEX8N3x8kE9VXrkk7yw/FepYDpEr9zQ.jpg)
Поясним, когда необходим запуск build.xml. 
Возможности Eclipse ограничены лишь превращением java-файлов в файлы байт-кода (то есть.class).
Запуск build.xml копирует project.xml из корня проектов в папку target (target/web/WEB-INF). Папка WEB-INF используется как рабочая директория для web-сервера. 
![](https://sun1-89.userapi.com/hA5_w4-h7iCE5jvaMoaX3hvyR01lM_YEjSAQig/gVXq4L5g0ug.jpg)
Также он запускает сборку проекта с помощью JavaScript.
Таким образом, запускать build.xml нужно лишь в тех случаях, когда были сделаны изменения в файлах JavaScript, шаблонах CSS или project.xml:
![](https://sun1-24.userapi.com/nupo766HFAEsnst49a8iMGWCFTCCmi054y7nMg/RQNdWJjoPWY.jpg)

