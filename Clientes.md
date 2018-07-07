# Clientes

## Tópicos:
* [Criando um novo cliente](https://github.com/victorcaina/getnet-php/wiki/Clientes#criando-um-novo-cliente)
* [Obtendo dados de um cliente cadastrado](https://github.com/victorcaina/getnet-php/wiki/Clientes#obtendo-dados-de-um-cliente-cadastrado)
* [Listando clientes cadastrados](https://github.com/victorcaina/getnet-php/wiki/Clientes#listando-clientes-cadastrados)

## Criando um novo cliente
Você precisa se [autenticar](https://github.com/victorcaina/getnet-php/wiki/Autentica%C3%A7%C3%A3o) antes de tudo e também você vai precisar do Seller Id, depois disso você precisa criar o Seller Id dentro da integração desta forma:

```php
	GetNet::setSellerId('61040993-...-4a8dcf5b890c');
```

Depois de setar o Seller Id você vai precisar criar uma array com essas informações:

PARÂMETRO | TIPO   | DESCRIÇÃO | EXEMPLO
--------- | ----   | --------- | -------
**seller_id**     | _string_  | Numero do seller id     | `Getnet::getSellerId()`
**customer_id**     | _integer_  | Identificador do cliente. Caso não seja informado, o sistema irá gerar um identificador no formato uuidv4 de 36 posições.     | `customer_21081826`
**first_name**    | _string_   | Primeiro nome do cliente      | `João`
**last_name**     | _string_  | Último nome do cliente     | `da Silva`
**document_type**     | _string_  | Tipo de documento do cliente     | pode ser `CPF` ou `CNPJ`
**document_number**     | _string[ 11 .. 15 ] characters_  | Número do documento do cliente (sem máscara)     |  `12345678912`
**birth_date**     | _string [YYYY-MM-DD]_  | Data de nascimento do cliente     |  `1976-02-21`
**phone_number**     | _string <= 15 characters_  | Número do telefone do cliente (sem máscara)     |  `5551999887766`
**celphone_number**     | _string <= 15 characters_  | Número do telefone celular do cliente (sem máscara)     |  `5551999887766`
**email**     | _string_  | Email do cliente     |  `customer@email.com.br`
**observation**     | _string_  | Observações     |  `O cliente tem interesse no plano x.`
**address**     | _array_  | Conjunto de dados referentes ao endereço do comprador     |

<br>

Depois de setar as informações basicas, vamos mandar para a API da GetNet desta forma:

```php
	$client = new GetNet_Customer(array $dados_clientes);
	$client->create();
```

<br><br>

## Obtendo dados de um cliente cadastrado
Você vai precisar do id do cliente já cadastrado na GetNet

PARÂMETRO | TIPO   | DESCRIÇÃO | EXEMPLO
--------- | ----   | --------- | -------
**customer_id**     | _string_  | Identificador do cliente     | `customer_21081826`

Você devera pegar assim as informações do cliente:

```php
	GetNet::setSellerId('61040993-...-4a8dcf5b890c');
	$client = new GetNet_Customer();
	$client->findById($customer_id);
```
<br><br>

## Listando clientes cadastrados

PARÂMETRO | TIPO   | DESCRIÇÃO | EXEMPLO
--------- | ----   | --------- | -------
**page**     | _number_  | Número da página em que inicia a paginação     | `1`
**limit**     | _number_  | Limite de resultados por página     | `10`

Você devera pegar a lista dos clientes assim :

```php
	GetNet::setSellerId('61040993-...-4a8dcf5b890c');
	$client = new GetNet_Customer();
	$client->all($page, $limit);
```