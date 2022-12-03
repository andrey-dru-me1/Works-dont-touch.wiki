## User

- **id** _long_ - id пользователя, уникальное
- **password** _byte[]_ - BCrypt хэш от пароля пользователя
- **login** _string_ - логин

## Card

- **id** _long_ - уникальный номер карты
- **palce** _string_ - идентификатор магазина (опицонально)
- **name** _string_ - название карты для пользователя
- **barcode** _string_ - штрихкод карты (опицонально)
- **owner** _long_ - uid пользователя - владельца карточки

## Image

- **id** _long_ - уникальный номер изображение, совпадает с названием файла
- **cardid** _long_ - связанная карточка карточка

## Custom place

- **id** _long_ 
- **name** _string_
- **cid** _long_ - id координат

## Coordinate

- **id** _long_
- **latitude** _double_
- **longitude** _double_