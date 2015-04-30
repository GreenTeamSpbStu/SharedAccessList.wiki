### Web service
Запуск в фоновом режиме: `java -jar /home/project/java/FWalletServer.jar 1>/dev/null 2>/dev/null &`

Рабочий порт https: 25565

### Регистрация

Запрос для регистрации осуществляется на адрес reg.api

Обязательные параметры для передачи:
* mail
* name
* passwd

В случае успеха ничего возвращается код 200 и пустой вывод, в противном случае код 500 и информация об ошибке.

Примеры запросов и ответов:

http://fwallet.tk:25565/reg.api?mail=suhininalex@gmail.com&name=suhininalex&passwd=11235813

* <пусто>

* {"message":"There is user with same email!","exception":"IllegalArgumentException"}

http://fwallet.tk:25565/reg.api?mail=suhininalex@gmail.com&name=suhininalex

* {"message":"Missing some input parameters!","exception":"IllegalArgumentException"}

### Авторизация

Запрос для авторизации осуществляется на адрес auth.api. В случае успеха возвращается уникальный токен для пользователя. Дальнейшие действия осуществляются при помощи токена.

Обязательные параметры для передачи:
* mail
* passwd

Примеры запросов и ответов:

http://fwallet.tk:25565/auth.api?mail=suhininalex@gmail.com&passwd=11235813

* {"token":"a7daaf9d3878325300fbd919750ff09a"}

* {"token":"8afebf0f260728d526a787050fabe069"}

http://fwallet.tk:25565/auth.api?mail=suhininalex@gmail.com&passwd=11235813

* {"message":"Wrong password or login!","exception":"IllegalAccessException"}

http://fwallet.tk:25565/auth.api?mail=suhininalex@gmail.com

* {"message":"Missing some input parameters!","exception":"IllegalArgumentException"}

### Создание группы
Запрос для создания группы осуществляется на адрес createGroup.api

Обязательные параметры для передачи:
* name
* ownerId
Обязательные параметры для передачи:
* description

Примеры запросов:
https://fwallet.tk:25565/createGroup?token=bedef62688f99659feebda4bfde09bfe&name=group1&ownerId=2

### Запрос данных о пользователе
Для получения данных о пользователе необходимо отправит запрос на адрес user.api
Обязательные параметры для передачи:
* token

Необязательные параметры:
* profile
* groups
* notifications

Примеры запроса - ответа

https://fwallet.tk:25565/user.api?token=bedef62688f99659feebda4bfde09bfe&profile

{"profile":{"mail":"suhininalex@gmail.com","name":"suhininalex","avatar":"http:\/\/www.gravatar.com\/avatar\/13a696376adb7380c6f6b7acaee0b01e?size=200"}}

https://fwallet.tk:25565/user.api?token=bedef62688f99659feebda4bfde09bfe&profile&groups&notifications

{"profile":{"mail":"suhininalex@gmail.com","name":"suhininalex","avatar":"http:\/\/www.gravatar.com\/avatar\/13a696376adb7380c6f6b7acaee0b01e?size=200"}} 

!!!groups и notifications пока не реализовано

###Кросс-доменные запросы
http://enable-cors.org/server_apache.html

Если страница делает CORS запрос, то необходимо НЕ использовать порт в адресе:

https://fwallet.tk:25565 - НЕ сработает

https://api.fwallet.tk - сработает