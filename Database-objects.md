## User

- **id** _long_ - id пользователя, уникальное
- **password** _byte[]_ - BCrypt хэш от пароля пользователя
- **login** _string_ - логин

## Card

- **id** _long_
- **palces** _long_ - идентификатор места (опицонально)
- **name** _string_ - название карты для пользователя
- **barcode** _string_ - штрихкод карты (опицонально)
- **ownerid** _long_ - uid пользователя - владельца карточки

## Image

- **id** _long_ - уникальный номер изображение, совпадает с названием файла
- **cardid** _long_ - связанная карточка карточка

## Places

- **id** _long_ - Место
- **name** _string_
- **isCustom** _boolean_ - 

## Coordinate

- **id** _long_
- **placeid** _long_ 
- **latitude** _double_
- **longitude** _double_