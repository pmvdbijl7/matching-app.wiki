# Sass
## What is it?
Sass is a preprocessor scripting language that is compiled into CSS. A preprocessor is a program that processes its input data to produce output that is used as input to another program. The output is said to be a preprocessed form of the input data, which is often used programs like compilers.

## Why use Sass
The Sass syntax has been developed to keep large and complicated style files organized. This is the case, because users can use the concept of Object Oriented Programming (OOP) with Sass. This means that you can develop your code into smaller packages. A few other examples of the usage of Sass are that you can use variables, for example, for colors. Because the colors are defined in one place as variables, you can be sure that you use the same colors everywhere. If you ever want to change a color, you only have to change it in one place.

In the example, you can see the way variables can be used with Sass.
```scss
$mainYellow: #EDB530;
```
```scss
h1 {
        color: $mainYellow;
    }
```

Another example that you can use with Sass is the concept of nesting. You can nest child elements into parent elements to keep your code organized but also to type less code. See the example below.
```scss
section {
    background-color: red;
    p {
        font-size: 0.2rem;
        &:first-of-type {
            font-size: 1.2rem;
        }
        &:last-of-type {
            font-size: 3rem;
        }
    }
```

## Sass used in our project
My first step to use Sass, was to install the live Sass compiler in VS Code. This will turn the Sass code into CSS, because the browser can't read Sass.
 
![Knipsel](https://user-images.githubusercontent.com/74137185/112823189-422b8600-9089-11eb-9073-6877045d8772.JPG)

The next step that I took was I created a ```style.scss``` file and I wrote some code in this file. With the activation of the live Sass compiler, there will be a ```style.css``` and a ```style.css.map``` generated. This is necessary, because this will turn your Sass code into css. After these tasks were completed, I was able to write Sass. 

Our style directory is the image below. I divided the code into multiple files to stay organized.

![Knipsel](https://user-images.githubusercontent.com/74137185/112824241-96833580-908a-11eb-8b61-48514a7d361b.JPG)

I also used variables to use our theme colors as efficient as possible.

![Knipsel](https://user-images.githubusercontent.com/74137185/112824931-6f793380-908b-11eb-8565-a2aadccbe367.JPG)

And ofcourse, I also used the concept of nesting.

![Knipsel](https://user-images.githubusercontent.com/74137185/112825128-ad765780-908b-11eb-86a1-c250af0309a9.JPG)

## Resources:
* Waarom je Sass moet gebruiken. (2018, 11 oktober). Het Nieuwe Web. https://hetnieuweweb.nl/waarom-sass-moet-gebruiken/
* Wikipedia contributors. (2021, 20 maart). Sass (stylesheet language). Wikipedia. https://en.wikipedia.org/wiki/Sass_(stylesheet_language)
* Wikipedia contributors. (2021a, maart 2). Preprocessor. Wikipedia. https://en.wikipedia.org/wiki/Preprocessor#:%7E:text=In%20computer%20science%2C%20a%20preprocessor,some%20subsequent%20programs%20like%20compilers.
* Learn Sass In 20 Minutes | Sass Crash Course. (2019, 13 maart). [Video]. YouTube. https://www.youtube.com/watch?v=Zz6eOVaaelI&t=689s

