## 1. Explicação: o que é JSON e por que ele se tornou tão popular para troca de dados entre aplicações.

### JSON é um código simples de guardar e trocar informações entre programas ou sistemas, ele usa uma estrutura bem parecida com os objetos do javaScript com pares de nome e valor, e é fácil de ler tanto por pessoas quanto por computadores.

*Exemplo:*
```json
{
  "nome": "Fernanda",
  "idade": 18,
  "curso": "TSI"
}
```
### nesse exemplo mostrado "nome", "idade" e "curso" é chave, já "Fernanda", 18, "TSI" é valor.

*Exemplo 2:*

```JSON
{
  "nome": "Kelvin",
  "idade": 17
}
```
### nesse exemplo mostrado "nome", "idade" é chave, já "Kelvin", 17, é valor.

### O JSON ficou popular pela facilidade de entender e por ser compatível com várias linguaguens, o JSON também é bastante leve, e organizado.
---
## 2. Diferença entre JSON.stringify() e JSON.parse()

### O que cada um faz:

 *`JSON.stringify()`* → transforma um objeto javaScript em texto JSON.  
 *`JSON.parse()`* → transforma um texto JSON de volta em objeto javaScript.

Explicação de forma simples:
> `stringify` empacota (vira texto)  
> `parse` desempacota (vira objeto)

---

### Exemplo prático:

```javascript
let aluno = { nome: "Kelvin", idade: 17 } ;

let txtJSON = JSON.stringify(aluno);
console.log(txtJSON);
//saída= {"nome":"Kelvin","idade":17}

let objtDeNovo = JSON.parse(txtJSON);
console.log(objtDeNovo.nome) ;
//saída= Kelvin
```

## 3. Considerando a string `"JavaScript é baseada em ECMA Script"`,:


### Verificar se contém a palavra "Script"
```js
let txt = "JavaScript é baseada em ECMA Script";
console.log(txt.includes("Script")); 
```
### Remover a palavra "JavaScript" e gerar uma nova string;
```js
let txt = "JavaScript é baseada em ECMA Script";
let novoTxt = txt.replace("JavaScript ", "");
console.log(novoTxt);
```
### Substituir "baseada" por "tem origem"
```js
let txt = "JavaScript é baseada em ECMA Script";
let txtFinal = txt.replace("baseada", "tem origem");
console.log(txtFinal);
```

## 4. Qual a vantagem de usar template strings (``) em vez de concatenação com + para criar strings complexas?

### Vantagem de usar Template Strings

A vantagem de usar template strings (``) é que elas deixam o código mais fácil de ler e escrever, com elas dá pra colocar variáveis dentro do texto sem precisar usar o "+".

### Exemplo:
Usando concatenação
```js
let nome = "Kelvin" ;
let idade = 17;
let txt1 = "Meu nome é " + nome + " e eu tenho " + idade + " anos.";
//guardado na variável (txt1)= 'Meu nome é Kelvin e eu tenho 17 anos.'
```
Usando template string
```js
let nome = "Kelvin";
let idade = 17 ;
let txt2 = `Meu nome é ${nome} e eu tenho ${idade} anos.` ;
//guardado na variável (txt2)= 'Meu nome é Kelvin e eu tenho 17 anos.'
```