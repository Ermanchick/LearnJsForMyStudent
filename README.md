# LearnJsForMyStudent
======================================================================
1. Переменные - это контейнеры для хранения данных.

// Создание переменных
let name = "Анна";          // Текст (строка)
let age = 25;               // Число
let isStudent = true;       // Логическое значение (true/false)
const PI = 3.14;           // Константа (нельзя изменить)

// Вывод в консоль
console.log(name);         // Анна
console.log(age);          // 25

======================================================================

2. Основные типы данных

// Строки (текст)
let text = "Привет мир!";
let userName = 'Вася';

// Числа
let number1 = 10;
let number2 = 3.14;
let negative = -5;

// Логические значения
let isTrue = true;
let isFalse = false;

// Массивы (списки)
let fruits = ["яблоко", "банан", "апельсин"];
let numbers = [1, 2, 3, 4, 5];

// Объекты
let person = {
    name: "Мария",
    age: 30,
    city: "Москва"
};

======================================================================

3. Арифметические операции

let a = 10;
let b = 3;

// Сложение
let sum = a + b;        // 13

// Вычитание
let difference = a - b; // 7

// Умножение
let product = a * b;    // 30

// Деление
let quotient = a / b;   // 3.333...

// Остаток от деления
let remainder = a % b;  // 1

// Увеличение на 1
a++;                    // теперь a = 11

// Уменьшение на 1
b--;                    // теперь b = 2

======================================================================

4. Ветвление (if/else)

let age = 18;

// Простое условие
if (age >= 18) {
    console.log("Вы совершеннолетний");
}

// Условие с else
if (age >= 18) {
    console.log("Можно водить машину");
} else {
    console.log("Еще рано водить машину");
}

// Несколько условий
let score = 85;

if (score >= 90) {
    console.log("Отлично!");
} else if (score >= 70) {
    console.log("Хорошо");
} else if (score >= 50) {
    console.log("Удовлетворительно");
} else {
    console.log("Неудовлетворительно");
}

======================================================================

5. Циклы

5.1 Цикл for
// Считаем от 1 до 5
for (let i = 1; i <= 5; i++) {
    console.log(i);  // 1, 2, 3, 4, 5
}

// Перебираем массив
let fruits = ["яблоко", "банан", "апельсин"];
for (let i = 0; i < fruits.length; i++) {
    console.log(fruits[i]);
}

5.2 Цикл while

// Считаем пока условие true
let count = 1;
while (count <= 3) {
    console.log(count);  // 1, 2, 3
    count++;
}

// Цикл do-while (выполняется минимум 1 раз)
let number = 5;
do {
    console.log(number);  // 5
    number++;
} while (number < 3);

======================================================================

6. Функции
// Простая функция
function sayHello() {
    console.log("Привет!");
}

// Вызов функции
sayHello();  // Привет!

// Функция с параметрами
function greet(name) {
    console.log("Привет, " + name + "!");
}

greet("Анна");  // Привет, Анна!
greet("Петя");   // Привет, Петя!

// Функция, которая возвращает значение
function multiply(a, b) {
    return a * b;
}

let result = multiply(5, 3);
console.log(result);  // 15

======================================================================

7. Работа со строками

let text = "JavaScript";

// Длина строки
console.log(text.length);  // 10

// Преобразование в верхний/нижний регистр
console.log(text.toUpperCase());  // JAVASCRIPT
console.log(text.toLowerCase());  // javascript

// Объединение строк
let firstName = "Иван";
let lastName = "Петров";
let fullName = firstName + " " + lastName;
console.log(fullName);  // Иван Петров

// Поиск в строке
let sentence = "Я изучаю JavaScript";
console.log(sentence.includes("изучаю"));  // true

======================================================================

8. Работа с массивами

let fruits = ["яблоко", "банан"];

// Добавление элементов
fruits.push("апельсин");  // в конец
fruits.unshift("груша");  // в начало

// Удаление элементов
fruits.pop();            // удаляет последний
fruits.shift();          // удаляет первый

// Длина массива
console.log(fruits.length);  // 2

// Поиск в массиве
console.log(fruits.includes("яблоко"));  // true

// Перебор массива
fruits.forEach(function(fruit) {
    console.log(fruit);
});
