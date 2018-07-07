# Transações

## Tópicos:
* [Boleto](https://github.com/victorcaina/getnet-php/wiki/Transa%C3%A7%C3%B5es#boleto)
  * [Transação de boleto](https://github.com/victorcaina/getnet-php/wiki/Transa%C3%A7%C3%B5es#transa%C3%A7%C3%A3o-de-boleto)
  * [Download pdf do boleto](https://github.com/victorcaina/getnet-php/wiki/Transa%C3%A7%C3%B5es)
  * [Download html do boleto](https://github.com/victorcaina/getnet-php/wiki/Transa%C3%A7%C3%B5es)
* [Cartão de crédito](https://github.com/victorcaina/getnet-php/wiki/Transa%C3%A7%C3%B5es#cart%C3%A3o-de-cr%C3%A9dito)
  * [Transação de cartão de crédito](https://github.com/victorcaina/getnet-php/wiki/Transa%C3%A7%C3%B5es#cart%C3%A3o-de-cr%C3%A9dito)

## Boleto

### Transação de boleto
Você precisa se [autenticar](https://github.com/victorcaina/getnet-php/wiki/Autentica%C3%A7%C3%A3o) antes de tudo e também você vai precisar do Seller Id, depois disso você precisa criar o Seller Id dentro da integração desta forma:

```php
	GetNet::setSellerId('61040993-...-4a8dcf5b890c');
```

Depois de setar o Seller Id você vai precisar criar uma array com essas informações:

PARÂMETRO | TIPO   | DESCRIÇÃO | EXEMPLO
--------- | ----   | --------- | -------
**seller_id**     | _string_  | Numero do seller id     | `Getnet::getSellerId()`
**amount**     | _integer_  | Valor a ser cobrado. Deve ser passado em centavos     | `1000`
**currency**    | _string_   | Identificação da moeda (Consultar código em [ISO_4217](https://en.wikipedia.org/wiki/ISO_4217)).      | `BRL`
**order**     | _array_  | Conjunto de dados para identificação da compra     | 
**boleto**     | _array_  | Conjunto de dados para geração do documento do boleto     | 
**customer**     | _array_  | Conjunto de dados referentes ao comprador     | 


Depois de setar as informações basicas, vamos mandar para a API da GetNet desta forma:

```php
	$transacao = new GetNet_Payment($array_informacoes_basicas);
	$transacao->charge('/boleto');
```

## Cartão de Crédito

### Transação de cartão de crédito
Você precisa se [autenticar](https://github.com/victorcaina/getnet-php/wiki/Autentica%C3%A7%C3%A3o) antes de tudo e também você vai precisar do Seller Id, depois disso você precisa criar o Seller Id dentro da integração desta forma:

```php
	GetNet::setSellerId('61040993-...-4a8dcf5b890c');
```
Depois de setar o Seller Id você vai precisar criar uma array com essas informações:

PARÂMETRO | TIPO   | DESCRIÇÃO | EXEMPLO
--------- | ----   | --------- | -------
**seller_id**     | _string_  | Numero do seller id     | `Getnet::getSellerId()`
**amount**     | _integer_  | Valor a ser cobrado. Deve ser passado em centavos     | `1000`
**currency**    | _string_   | Identificação da moeda (Consultar código em [ISO_4217](https://en.wikipedia.org/wiki/ISO_4217)).      | `BRL`
**order**     | _array_  | Conjunto de dados para identificação da compra     | 
**customer**     | _array_  | Conjunto de dados referentes ao comprador     | 
**device**     | _array_  | Conjunto de dados referentes ao dispositivo utilizado pelo comprador     | 
**shippings**     | _array_  | Conjunto de dados referentes ao endereço de entrega     | 
**credit**     | _array_  | Conjunto de dados referentes a transação de crédito     | 

Depois de setar as informações basicas, vamos mandar para a API da GetNet desta forma:

```php
	$transacao = new GetNet_Payment($array_informacoes_basicas);
	$transacao->charge('/credit');
```