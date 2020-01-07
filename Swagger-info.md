Swaggers GUI går att nå via [http://localhost:8080/api/apiee/index.html](http://localhost:8080/api/apiee/index.html) när backend delen av applikationen körs.


Alla rest klasser som innehåller @Api("endpointens namn") - annotationen, läser Swagger automatiskt av och går att se/testa i GUI't.

Jag har använt detta dependency som visade sig vara det snabbaste sättet jag hittade för att kombinera Swagger med Java ee och Tom ee: [Apiee](https://www.phillip-kruger.com/post/apiee/)

Det räckte med att lägga till dependencyt i pom.xml för att få igång en bas och nå GUI't. Det finns mer information på sidan om ytterligare konfigurationer och annotationer för den som är intresserad av att lägga till mer :)