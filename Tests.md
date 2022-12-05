### JSON tests in Postman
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
##