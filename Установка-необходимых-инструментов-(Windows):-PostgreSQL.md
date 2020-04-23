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
