# Instalação

## Pré-Requisitos
 - Jquery >= 3.*
 - Bootstrap >= 4.*
 - Laravel-Mix >= 6.0

## Instalação
 - Após a configuração padrão do laravel, vá a raiz do seu projeto, e execute os seguintes comandos para instalar o laravel-mix.

 `npm init -y`

 `npm install laravel-mix --save-dev`

 - Instalar os pacotes necessarios para o laravel-crud.

`npm install jquery jquery-ui jquery-validation jquery.checkboxes select2`

 - Cire o arquivo webpack.mix.js

 `touch webpack.mix.js`

 - Dentro do arquivo webpack.mix.js, coloque o seguinte codigo.
```
 const mix = require("laravel-mix"); //Chama o larave-mix

 //Arquivos padrão do App's Laravel
 mix.js("resources/js/app.js", "public/assets/js/app.js")
    .css("resources/css/app.css", "public/assets/css/app.css");

 //Arquivos da biblioteca do laravel-crud
 mix.js(
     "vendor/impactasolucoes/laravel-crud/Assets/app.js",
     "public/vendor/impactasolucoes/laravel-crud"
 ).sass(
     "vendor/impactasolucoes/laravel-crud/Assets/app.scss",
     "public/vendor/impactasolucoes/laravel-crud"
 );
```

 - Adicionar no arquivo composer.json, da raiz do seu projeto o seguinte codigo.

```
 "require": {
        "impactasolucoes/laravel-crud": "dev-main",
 },
 "repositories": [
    {
        "type": "vcs",
        "url": "https://github.com/impactasolucoes/laravel-crud.git"
    }
 ]

```

 - Após isso, rodar os seguintes comandos 

`composer install`

`npm install`

`npm run dev`

`npx mix`

 - Adicionar no header do seu blade principal o seguinte codigo.

 `<link rel="stylesheet" media="screen" href="/vendor/impactasolucoes/laravel-crud/app.css" />`

 - Adicionar antes da tag de encerramento do body do blade principal o seguinte codigo.

`<script src="/vendor/impactasolucoes/laravel-crud/app.js"></script>`