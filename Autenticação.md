# Autenticação
Para se autenticar na Getnet você vai precisar do seu Client Id e Client Secret

## Geração do token de acesso
Com suas credenciais criei uma array com esses dados e utilize o método `authorize` do arquivo `GetNet_Token`, da seguinte forma:

```php
	$authenticate = [
		'client_id' 	=> 'eb153ef1-4e41-4898-92d4-ee407e47b199',
		'client_secret' => 'fcf1e007-5cf9-4fda-830d-e51f9de0b9e6'
	];

	$authorization = new GetNet_Token($authenticate);
	$authorization->authorize();
```