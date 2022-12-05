# Descriptions
Были протестированы следующие API:
- User
- Card
- Image
С помощью которых, можно добавлять изображения, координаты, названия мест и их координаты.
### UserAPI:
* Регистрация (нового пользователя, и недобавления с существующим логином)
* Изменение пароля (существующего логина, несуществующего, автор/неавторизаванного пользователя)
### CardAPI:
* Добавление карточки (дисконтной) в формате JSON с определенными параметрами (название, баркод, список локаций)
* Получение Всех карточек пользователя
* Получение карточки по её Id
* Изменение карточки по Id (вместе с её содержимым, добавление новых локаций, удаление. и т.п.) через передачу нового состояния (новой карточки)
### ImageAPI:
* Загрузить к какой-либо карточке
* Получение изображения
* Изменение изображения по её id (т.е. изменение содержимого, оставляя изображение с тем же id)]





# JSON tests in Postman
## Authorisation
`{
	"info": {
		"_postman_id": "e818b7a0-b1b7-479f-b3b8-123e55ed2b3f",
		"name": "Authorization",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
		"_exporter_id": "24775868"
	},
	"item": [
		{
			"name": "Registration",
			"request": {
				"method": "POST",
				"header": [
					{
						"key": "Login",
						"value": "Hello",
						"type": "text"
					},
					{
						"key": "Password",
						"value": "World",
						"type": "text"
					}
				],
				"url": {
					"raw": "https://localhost:8080/v1.0/auth/registration",
					"protocol": "https",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"v1.0",
						"auth",
						"registration"
					]
				}
			},
			"response": []
		},
		{
			"name": "RegistrationUncorrect",
			"request": {
				"method": "GET",
				"header": [
					{
						"key": "Login",
						"value": "-",
						"type": "text"
					},
					{
						"key": "Password",
						"value": "",
						"type": "text"
					}
				],
				"url": {
					"raw": "https://localhost:8080/v1.0/auth/registration",
					"protocol": "https",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"v1.0",
						"auth",
						"registration"
					]
				}
			},
			"response": []
		},
		{
			"name": "TestAuthorizedPerson",
			"protocolProfileBehavior": {
				"disabledSystemHeaders": {}
			},
			"request": {
				"auth": {
					"type": "basic",
					"basic": [
						{
							"key": "username",
							"value": "Hello",
							"type": "string"
						},
						{
							"key": "password",
							"value": "World",
							"type": "string"
						}
					]
				},
				"method": "GET",
				"header": [],
				"url": {
					"raw": "https://localhost:8080/v1.0/auth/test",
					"protocol": "https",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"v1.0",
						"auth",
						"test"
					]
				}
			},
			"response": []
		},
		{
			"name": "TestUnAuthorizedPerson",
			"event": [
				{
					"listen": "prerequest",
					"script": {
						"exec": [
							""
						],
						"type": "text/javascript"
					}
				},
				{
					"listen": "test",
					"script": {
						"exec": [
							""
						],
						"type": "text/javascript"
					}
				}
			],
			"request": {
				"auth": {
					"type": "noauth"
				},
				"method": "GET",
				"header": [],
				"url": {
					"raw": "https://localhost:8080/v1.0/auth/test?",
					"protocol": "https",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"v1.0",
						"auth",
						"test"
					],
					"query": [
						{
							"key": "",
							"value": null
						}
					]
				}
			},
			"response": []
		}
	]
}`
## CardAPI
{
	"info": {
		"_postman_id": "4fa1d9f7-b9ff-4f29-a2d9-614fd2c32cec",
		"name": "CardAPI",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
		"_exporter_id": "24775868"
	},
	"item": [
		{
			"name": "AddCard",
			"request": {
				"auth": {
					"type": "basic",
					"basic": [
						{
							"key": "password",
							"value": "World",
							"type": "string"
						},
						{
							"key": "username",
							"value": "Hello",
							"type": "string"
						}
					]
				},
				"method": "POST",
				"header": [],
				"body": {
					"mode": "raw",
					"raw": "{\"name\": \"Hello\", \"barcode\": \"3228\"}",
					"options": {
						"raw": {
							"language": "json"
						}
					}
				},
				"url": {
					"raw": "https://localhost:8080/v1.0/cards/add",
					"protocol": "https",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"v1.0",
						"cards",
						"add"
					]
				}
			},
			"response": []
		},
		{
			"name": "getCardNoAuth",
			"request": {
				"method": "GET",
				"header": []
			},
			"response": []
		},
		{
			"name": "getCards",
			"request": {
				"auth": {
					"type": "basic",
					"basic": [
						{
							"key": "password",
							"value": "World",
							"type": "string"
						},
						{
							"key": "username",
							"value": "Hello",
							"type": "string"
						}
					]
				},
				"method": "GET",
				"header": [],
				"url": {
					"raw": "https://localhost:8080/v1.0/cards/getList",
					"protocol": "https",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"v1.0",
						"cards",
						"getList"
					]
				}
			},
			"response": []
		},
		{
			"name": "getCard",
			"request": {
				"auth": {
					"type": "basic",
					"basic": [
						{
							"key": "password",
							"value": "World",
							"type": "string"
						},
						{
							"key": "username",
							"value": "Hello",
							"type": "string"
						}
					]
				},
				"method": "GET",
				"header": [],
				"url": {
					"raw": "https://localhost:8080/v1.0/cards/get?id=2",
					"protocol": "https",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"v1.0",
						"cards",
						"get"
					],
					"query": [
						{
							"key": "id",
							"value": "2"
						}
					]
				}
			},
			"response": []
		},
		{
			"name": "Edit",
			"request": {
				"auth": {
					"type": "basic",
					"basic": [
						{
							"key": "password",
							"value": "World",
							"type": "string"
						},
						{
							"key": "username",
							"value": "Hello",
							"type": "string"
						}
					]
				},
				"method": "POST",
				"header": [],
				"body": {
					"mode": "raw",
					"raw": "{\r\n    \"id\": 2,\r\n    \"name\": \"NewWorld\",\r\n    \"barcode\": \"8223\",\r\n    \"locations\": [\r\n        {\r\n            \"name\": \"NSU\",\r\n            \"isCustom\": true,\r\n            \"coordinates\":[\r\n                {\r\n                    \"latitude\": 32.2,\r\n                    \"longitude\": 22.8\r\n                }\r\n            ]\r\n        }\r\n    ]\r\n}",
					"options": {
						"raw": {
							"language": "json"
						}
					}
				},
				"url": {
					"raw": "https://localhost:8080/v1.0/cards/edit",
					"protocol": "https",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"v1.0",
						"cards",
						"edit"
					]
				}
			},
			"response": []
		}
	]
}
## ImageAPI
{
	"info": {
		"_postman_id": "a81cc07f-a63a-42ff-ae5f-697db15e8662",
		"name": "Images",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
		"_exporter_id": "24775868"
	},
	"item": [
		{
			"name": "Upload",
			"request": {
				"auth": {
					"type": "basic",
					"basic": [
						{
							"key": "password",
							"value": "World",
							"type": "string"
						},
						{
							"key": "username",
							"value": "Hello",
							"type": "string"
						}
					]
				},
				"method": "POST",
				"header": [],
				"body": {
					"mode": "formdata",
					"formdata": [
						{
							"key": "file",
							"type": "file",
							"src": "/C:/Users/Mihail/AppData/Local/Postman/app-10.5.2/Squirrel-UpdateSelf.log"
						}
					]
				},
				"url": {
					"raw": "https://localhost:8080/v1.0/images/upload?cardId=1",
					"protocol": "https",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"v1.0",
						"images",
						"upload"
					],
					"query": [
						{
							"key": "cardId",
							"value": "1"
						}
					]
				}
			},
			"response": []
		},
		{
			"name": "getImage",
			"request": {
				"auth": {
					"type": "basic",
					"basic": [
						{
							"key": "password",
							"value": "World",
							"type": "string"
						},
						{
							"key": "username",
							"value": "Hello",
							"type": "string"
						}
					]
				},
				"method": "GET",
				"header": [],
				"url": {
					"raw": "https://localhost:8080/v1.0/images/get?id=2",
					"protocol": "https",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"v1.0",
						"images",
						"get"
					],
					"query": [
						{
							"key": "id",
							"value": "2"
						}
					]
				}
			},
			"response": []
		},
		{
			"name": "New Request",
			"protocolProfileBehavior": {
				"disableBodyPruning": true
			},
			"request": {
				"auth": {
					"type": "basic",
					"basic": [
						{
							"key": "password",
							"value": "World",
							"type": "string"
						},
						{
							"key": "username",
							"value": "Hello",
							"type": "string"
						}
					]
				},
				"method": "GET",
				"header": [],
				"body": {
					"mode": "formdata",
					"formdata": [
						{
							"key": "file",
							"type": "file",
							"src": "/D:/124.txt"
						}
					]
				},
				"url": {
					"raw": "https://localhost:8080/v1.0/images/edit?id=2",
					"protocol": "https",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"v1.0",
						"images",
						"edit"
					],
					"query": [
						{
							"key": "id",
							"value": "2"
						}
					]
				}
			},
			"response": []
		}
	]
}
## ChangePasswords
{
	"info": {
		"_postman_id": "ea10c432-e56e-440e-a22f-7af9615b54fd",
		"name": "test password change",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
		"_exporter_id": "24775868"
	},
	"item": [
		{
			"name": "Registration",
			"request": {
				"method": "POST",
				"header": [
					{
						"key": "Login",
						"value": "16",
						"type": "text"
					},
					{
						"key": "Password",
						"value": "000",
						"type": "text"
					}
				],
				"url": {
					"raw": "https://localhost:8080/v1.0/auth/registration",
					"protocol": "https",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"v1.0",
						"auth",
						"registration"
					]
				}
			},
			"response": []
		},
		{
			"name": "ChangePassword",
			"request": {
				"auth": {
					"type": "basic",
					"basic": [
						{
							"key": "password",
							"value": "000",
							"type": "string"
						},
						{
							"key": "username",
							"value": "16",
							"type": "string"
						}
					]
				},
				"method": "POST",
				"header": [
					{
						"key": "Password",
						"value": "123",
						"type": "text"
					}
				],
				"url": {
					"raw": "https://localhost:8080/v1.0/auth/change/password",
					"protocol": "https",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"v1.0",
						"auth",
						"change",
						"password"
					]
				}
			},
			"response": []
		}
	]
}

# Скриншоты тестов:
### Регистрация
![image](https://user-images.githubusercontent.com/91008014/205697013-c932e006-de61-49c1-8eef-8266511e55ad.png)

### Проверка на зарегестрированность
![image](https://user-images.githubusercontent.com/91008014/205697132-fba54c53-d7f2-4045-979b-303df9c4de1b.png)

### Добавление карты
![image](https://user-images.githubusercontent.com/91008014/205697500-9c046dfc-2562-44ae-bc67-db01e25a4847.png)

### Получение карточки по Id
![image](https://user-images.githubusercontent.com/91008014/205697682-b1be6edf-a43f-4b3d-be86-548a4756c034.png)

### Изменение карточки
![image](https://user-images.githubusercontent.com/91008014/205697870-2ba7ba38-41e5-4730-9b5a-22cd3cf1b677.png)

### Добавление изображения
![image](https://user-images.githubusercontent.com/91008014/205698042-da184efa-1ce6-45b9-800a-cf5bb6d84901.png)

### Получение изображения (на скриншоте .txt загружал)
![image](https://user-images.githubusercontent.com/91008014/205699514-de61aceb-10ca-41c2-851b-fafc63ac4995.png)
 