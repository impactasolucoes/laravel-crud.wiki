# Instalação

## Pré-Requisitos
 - Jquery >= 3.*
 - Bootstrap >= 4.*
 - Laravel-Mix >= 6.0

## Instalação
 - Após a configuração padrão do laravel, vá a raiz do seu projeto, e execute os seguintes comandos para instalar o laravel-mix.

 `npm init -y`

 `npm install laravel-mix --save-dev`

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

 - Após isso, rodar os seguintes comandos 

`composer install`

`npm install`

`npm run dev`

`npx mix`