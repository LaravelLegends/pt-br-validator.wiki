# Regra: `formato_cnpj`

O validador `formato_cnpj` tem como finalidade validar se determinado CNPJ possui a máscara correta.

Exemplo

```php

$this->validate($request, [
    'cnpj' => 'required|formato_cnpj'
]);

```

Para que essa regra retorne `true`,  é necessário que o CNPJ contenha a máscara `00.000.000/0000-00`.

**Observação**: Não confundir a regra `formato_cnpj` com `cnpj`, pois `formato_cnpj` validará apenas o formato. Se houver necessidade de validar o CNPJ juntamente com sua máscara, utilize a regra `cnpj` em conjunto.

Exemplo: 

```php

$this->validate($request, [
   'cnpj' => 'required|formato_cnpj|cnpj'
]);

```

No caso acima, você está exibindo que o CNPJ seja "real" e que ele tenha o formato. As regras foram criadas separadamente para casos onde o desenvolvedor prefira usar o CNPJ sem máscara.

