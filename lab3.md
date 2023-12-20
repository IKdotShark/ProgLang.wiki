# Ru description
Для компиляции требуется flex, gcc, bison, в директории [ProgLang](https://github.com/IKdotShark/ProgLang) находится makefile с помощью которого можно установить все необходимое.
Достаточно находясь в директории с этим фалом прописать `make install`. 
Будет полезно прочитать книгу [Flex & Bison by John Levine](https://www.oreilly.com/library/view/flex-bison/9780596805418/) 
Так же будет полезно для понимания посмотреть [Видео-курс](https://www.youtube.com/watch?v=POjnw0xEVas&list=PLIrl0f9NJZy4oOOAVPU6MyRdFjJFGtceu).
## lab3_1
Нам требуется написать программу, чтобы она выводила переданный токен.
Эта программа представляет собой простой лексический анализатор, реализованный на языке C с помощью инструмента Flex (Fast Lexical Analyser Generator). Он распознает и классифицирует различные токены во входном потоке, такие как целые числа, буквы, слова, и тд.

### Правила распознавания токенов:
* Целое число: последовательность цифр. 
* Буква: один буквенный символ. 
* Слова: Последовательность букв алфавита. 
* Число с плавающей запятой/двойное число: числовая последовательность с десятичной точкой. 
* Сумма: оператор сложения +. 
* Вычитание: Оператор вычитания -. 
* Умножение: Оператор умножения *. 
* Деление: Оператор деления /.

Функция Errors выводит, что произошла ошибка, в случае если такого токена не существует.
Выход из программы осуществляется с помощью базового сочетания клавиш: `Ctrl+c` и с помощью добавленной функции через ввод: `:exit`. 

### Как использовать программу:
* Скомпилируйте программу:  `flex lab3_1.l` , после `gcc lex.yy.c -o lab3_1 -lfl`
* Запустите программу: `./lab3_1`
* Введите текст в консоль, и программа определит и распечатает соответствующие токены. 
* Выход: Введите `:exit` и нажмите Enter.

## lab3_2
Эта программа состоит из лексического анализатора (lab3_2.l), парсера (lab3_2.y) и основной программы (lab3_2.c). Вместе они формируют простой арифметический парсер, который вычисляет базовые математические выражения.

### Лексический анализатор (lab3_2.l)
Этот файл определяет правила распознавания токенов во входном потоке. Токены:
* Целое число ([0–9]+): распознает последовательность цифр и возвращает тип токена INTEGER.
* Операторы (+, -, *, /, (, )): распознает и возвращает соответствующие типы токенов (SUM, SUB, MUL, DIV, OBRACE, EBRACE).
* Конец строки (=): указывает конец выражения и возвращает тип токена EOL.
* Пробелы ([ \t]+): пропускает пробелы.

### Парсер (lab3_2.y)
Этот файл определяет грамматические правила для анализа входных данных.
* Терминалы (INTEGER, SUM, SUB, MUL, DIV, OBRACE, EBRACE, EOL): типы токенов, распознаваемые лексером.
* Нетерминалы (исчисление, опыт, фактор, термин): компоненты грамматики.
* Семантические действия: выполнение действий во время анализа, например оценка выражений.

### Как использовать программу:
* Скомпилируйте программу (так как имеется makefile для сборки этой программы): `make -f make_lab3_2`
* Запустите программу: `./lab3_2`
* Введите математическое выражение состоящее из чисел, *, /, -, +. для получения результата введите '='.
* Выход: Введите `:exit` и нажмите Enter

Так же в makefile есть возможность удалить временные файлы командой: `make -f make_lab3_2 clean`

## lab3_3
Эта программа представляет собой транслятор, который преобразует арифметические выражения из инфиксной записи (обычной математической записи) в постфиксную запись (обратную польскую запись). Она использует лексический анализатор (lab3_3.l), парсер (lab3_3.y).

### Лексический Анализатор (lab3_3.l)
* Число ([0-9]+(\.[0-9]+)?): Распознает числа, включая десятичные, и возвращает токен NUMBER.
* Операторы и скобки ([-+*/(){}]): Распознают и возвращают соответствующие символы.
* Конец строки (\n): Индицирует конец выражения и возвращает токен EOL.
* Пробелы и табуляция ([ \t]): Пропускают пробелы.

### Парсер (lab3_3.y)
* Терминалы (NUMBER, EOL): Типы токенов, распознаваемых лексером.
* Нетерминалы (comman, exp, term, factor): Компоненты грамматики.
* Семантические Действия: Выполняются действия во время разбора для вывода постфиксной записи.

### Как использовать программу:
* Скомпилируйте программу (так как имеется makefile для сборки этой программы): `make -f make_lab3_3`
* Запустите программу: `./lab3_3`
* Введите математическое выражение в инфиксной форме.

Так же в makefile есть возможность удалить временные файлы командой: `make -f make_lab3_3 clean`

## lab3_4
Организовать вычисление выражений с использованием абстрактного синтаксического дерева. Для этого описать необходимые структуры и функции, осуществляющие построение абстрактного синтаксического дерева при разборе, а также его рекурсивных обход и вычисление арифметического выражения. В качестве основы грамматики использовать синтаксис арифметических выражений из лекции 3 (Слайд 9):
```
expr -> expr +term | expr - term | term
term -> term * factor | term / factor | factor
factor -> digit | (expr)
```

Для понимания будет полезно ознакомиться с примерами решений подобных [заданий](https://onedrive.live.com/?authkey=%21AOAzUTqvKDJwQak&id=C361FDB06D7F8F4D%2119535&cid=C361FDB06D7F8F4D)


### Лексический Анализатор (lab3_4.l)

- **Число ([0-9]+(.[0-9]+)?):** Распознает числа, включая десятичные, и возвращает токен `NUM`, при этом конвертируя строковое представление в тип `double`.
- **Операторы и скобки ([{}+-/*]):** Правила для распознавания и возвращения соответствующих символов, представляющих арифметические операторы и скобки.
- **Конец строки (\n):** Распознает конец строки и возвращает токен, указывающий на завершение строки.
- **Пробелы и табуляция ([ \t]):** Игнорируют пробелы и табуляции.
- **Любой другой символ (.):** Если лексер не может распознать символ, вызывается функция `Errors`, выводящая сообщение об ошибке.

### Парсер (lab3_4.y)

- **Структура AST:** Использует структуры данных для представления абстрактного синтаксического дерева (AST). Узлы могут представлять числовые значения (`'Cons'`) или операторы (`'+'`, `'-'`, `'*'`, `'/'`).
- **Семантические Действия:** Во время разбора выполняются действия для построения AST и вычисления значений. Например, функции `newast` и `newnum` создают узлы AST для операторов и числовых значений соответственно. Функция `expcheck` вычисляет значение выражения, представленного AST.
- **Освобождение Памяти (freeingmem):** Функция рекурсивно освобождает память, занимаемую узлами AST, предотвращая утечки памяти.
- **Основная Программа (main):** Включает вызов `yyparse` для запуска парсера. Завершается возвращением кода 0.

### Как использовать программу:
* Скомпилируйте программу (так как имеется makefile для сборки этой программы): `make -f make_lab3_4`
* Запустите программу: `./lab3_4`
* Введите математическое выражение.

Так же в makefile есть возможность удалить временные файлы командой: `make -f make_lab3_4 clean`
## Подробное описание некоторых частей программы
### Объявление структур данных

```
struct ast {     
	int nodetype;
	struct ast *l;
	struct ast *r; 
};
struct numvalue {
	int nodetype;
	double num; 
};
```

Структура `ast` представляет узел абстрактного синтаксического дерева (AST) и содержит информацию о типе узла (`nodetype`) и указатели на левое (`l`) и правое (`r`) поддеревья.

Структура `numvalue` представляет узел с числовым значением в AST и содержит тип узла (`nodetype`) и значение числа (`num`).

### Объявление функций
```
struct ast *newast(int nodetype, struct ast *l, struct ast *r);
struct ast *newnum(double d);
double expcheck(struct ast *);
void freeingmem(struct ast *);
```


- **`newast`:** Создает новый узел AST с заданным типом узла, левым и правым поддеревьями.
- **`newnum`:** Создает новый узел с числовым значением.
- **`expcheck`:** Вычисляет значение выражения, представленного AST.
- **`freeingmem`:** Освобождает память, выделенную для узлов AST.

### Объявление типов
```
%union {     
	struct ast *a;
	double d; 
}
```

Определяет типы данных, которые могут быть возвращены лексическим анализатором (`lex`). В данном случае, тип `a` может быть указателем на структуру `ast`, а тип `d` - числовым значением (`double`).

### Объявление токенов

```
%token <d> NUM 
%token SUM SUB MUL DIV 
%left SUM SUB 
%left MUL DIV
```

Определяет токены, которые могут быть распознаны лексическим анализатором. `NUM` представляет числовые значения, а `SUM`, `SUB`, `MUL`, `DIV` - операторы сложения, вычитания, умножения и деления. Указываются ассоциативности операторов.

### Объявление типа для выражений

`%type <a> expr`

Указывает, что `<a>` (указатель на структуру `ast`) является типом выражений (`expr`) в синтаксическом анализаторе (`yacc`).

### Описание грамматики

```
program: expr { printf("Result: %lf\n", expcheck($1)); freeingmem($1); }  
expr: NUM { $$ = newnum($1); }     
	| expr SUM expr { $$ = newast('+', $1, $3); }     
	| expr SUB expr { $$ = newast('-', $1, $3); }     
	| expr MUL expr { $$ = newast('*', $1, $3); }     
	| expr DIV expr { $$ = newast('/', $1, $3); }     
	| '(' expr ')' { $$ = $2; }
```

Определяет правила грамматики для разбора арифметических выражений. Создаются узлы AST в соответствии с правилами.

### Определение функций

```
struct ast *newast(int nodetype, struct ast *l, struct ast *r) { ... }  
struct ast *newnum(double d) { ... }  
double expcheck(struct ast *node) { ... }  
void freeingmem(struct ast *node) { ... }  
int main() {     
	yyparse();     
	return 0; 
}  
void yyerror(const char *s) {     
	fprintf(stderr, "Error: %s\n", s); 
}
```

- **`newast`:** Создает новый узел AST для операторов.
- **`newnum`:** Создает новый узел AST для числовых значений.
- **`expcheck`:** Вычисляет значение выражения, представленного AST.
- **`freeingmem`:** Рекурсивно освобождает память, выделенную под AST.
- **`main`:** Запускает парсер (`yyparse`) для обработки входных данных.
- **`yyerror`:** Функция, вызываемая при обнаружении ошибки во время разбора, выводит сообщение об ошибке.

### Обработка ошибок

```void Errors(){
	printf("Something went wrong"); 
}  
int yywrap() {
	return 0; 
}
```

- **`Errors`:** Выводит сообщение об ошибке в случае неудачного распознавания токена.
- **`yywrap`:** Возвращает 0, указывая на завершение работы лексического анализатора после окончания ввода.

Эта программа представляет собой интерпретатор арифметических выражений, который создает AST, вычисляет результат и освобождает память, предотвращая утечки.

## Если все еще не понятно
### 1. `struct ast *newast(int nodetype, struct ast *l, struct ast *r)`

Эта функция создает новый узел AST для операторов (`+`, `-`, `*`, `/`).

- **Аргументы:**
    - `nodetype`: Тип узла (оператор).
    - `l`: Указатель на левое поддерево.
    - `r`: Указатель на правое поддерево.

- **Действия:**
    - Выделяет память для нового узла AST.
    - Проверяет успешность выделения памяти.
    - Заполняет поля узла (`nodetype`, `l`, `r`).
    - Возвращает указатель на новый узел.
### 2. `struct ast *newnum(double d)`

Эта функция создает новый узел AST для числовых значений.

- **Аргументы:**
    - `d`: Значение числа.

- **Действия:**    
    - Выделяет память для нового узла с числовым значением.
    - Проверяет успешность выделения памяти.
    - Заполняет поля узла (`nodetype` и `num`).
    - Возвращает указатель на новый узел.
### 3. `double expcheck(struct ast *node)`

Эта функция вычисляет значение выражения, представленного AST.

- **Аргументы:**
    - `node`: Указатель на узел AST.

- **Действия:**    
    - Проверяет, не является ли узел пустым.
    - Использует рекурсивный подход для вычисления значения выражения в зависимости от типа узла:
    - Если узел представляет числовое значение (`'Cons'`), возвращает это значение.
     - Если узел представляет оператор (`+`, `-`, `*`, `/`), рекурсивно вычисляет значения левого и правого поддеревьев и применяет оператор.
### 4. `void freeingmem(struct ast *node)`

Эта функция рекурсивно освобождает память, выделенную под узлы AST.

- **Аргументы:**
    - `node`: Указатель на узел AST.

- **Действия:**    
    - Проверяет, не является ли узел пустым.
    - Использует рекурсивный подход для освобождения памяти для левого и правого поддеревьев, а затем освобождает память для текущего узла.

Эти функции работают вместе для создания, вычисления и освобождения памяти для AST, представляющего арифметическое выражение.

# Eng description
Compilation requires flex, gcc, bison, in the [ProgLang](https://github.com/IKdotShark/ProgLang) directory there is a makefile with which you can install everything you need.
It is enough to write `make install` in the directory with this file.

It will also be useful for understanding to watch the [Video course](https://www.youtube.com/watch?v=POjnw0xEVas&list=PLIrl0f9NJZy4oOOAVPU6MyRdFjJFGtceu).

## lab3_1
This program is a simple lexical analyzer implemented in C using the Flex (Fast Lexical Analyzer Generator) tool. It recognizes and categorizes different tokens in an input stream, such as integer numbers, letters, words, float/double numbers, and basic arithmetic operators.

### Token Recognition Rules:
* Integer Number: Sequence of digits.
* Letter: Single alphabetic character.
* Words: Sequence of alphabetic characters.
* Float/Double Number: Numeric sequence with a decimal point.
* Summ: Addition operator +.
* Subtraction: Subtraction operator -.
* Multiplication: Multiplication operator *.
* Division: Division operator /.

The Errors function displays that an error occurred if such a token does not exist.
Exiting the program is done using the basic keyboard shortcut: `Ctrl+c` and using the added function via input: `:exit`.

### How to use:
* Compile the Program: `flex lab3_1.l` and `gcc lex.yy.c -o lab3_1 -lfl`
* Run the Program: `./lab3_1`
* Enter text into the console, and the program will identify and print the corresponding tokens.
* Shutdown the programm: type `Exit:` and press Enter.

## lab3_2
This program consists of a lexical analyzer (lab3_2.l), a parser (lab3_2.y), and a main program (lab3_2.c). Together, they form a simple arithmetic parser that evaluates basic mathematical expressions.

### Lexical Analyzer (lab3_2.l)
This file defines the rules for recognizing tokens in the input stream. Tokens:
* Integer Number ([0-9]+): Recognizes a sequence of digits and returns the token type INTEGER.
* Operators (+, -, *, /, (, )): Recognizes and returns the corresponding token types (SUM, SUB, MUL, DIV, OBRACE, EBRACE).
* End of Line (=): Indicates the end of the expression and returns the token type EOL.
* Whitespace ([ \t]+): Skips whitespaces.

### Parser (lab3_2.y)
This file specifies the grammar rules for parsing the input.
* Terminals (INTEGER, SUM, SUB, MUL, DIV, OBRACE, EBRACE, EOL): Token types recognized by the lexer.
* Non-terminals (calclist, exp, factor, term): Components of the grammar.
* Semantic Actions: Perform actions during parsing, such as evaluating expressions.

### How to use:
* Compile the program (since there is a makefile to build this program): `make -f make_lab3_2`
* Run the program: `./lab3_2`
* Enter a mathematical expression consisting of numbers, *, /, -, +. enter '=' to get the result.
* Shutdown the programm: type `Exit:` and press Enter.

Also in the makefile it is possible to delete temporary files with the command: `make -f make_lab3_2 clean`

## lab3_3
This program is a translator that converts arithmetic expressions from infix notation (regular mathematical notation) to postfix notation (reverse Polish notation). It uses a lexical analyzer (lab3_3.l), a parser (lab3_3.y).

### Lexical Analyzer (lab3_3.l)
* Number ([0-9]+(\.[0-9]+)?): Recognizes numbers, including decimals, and returns the NUMBER token.
* Operators and parentheses ([-+*/(){}]): Recognize and return matching characters.
* End of line (\n): Indicates the end of an expression and returns an EOL token.
* Spaces and tabs ([ \t]): Skips spaces.

### Parser (lab3_3.y)
* Terminals (NUMBER, EOL): Types of tokens recognized by the lexer.
* Nonterminals (comman, exp, term, factor): Grammar components.
* Semantic Actions: Perform parsing-time actions to output the postfix notation.

### How to use the program:
* Compile the program (since there is a makefile to build this program): `make -f make_lab3_3`
* Run the program: `./lab3_3`
* Enter a mathematical expression in infix form.

Also in the makefile it is possible to delete temporary files with the command: `make -f make_lab3_3 clean`

## lab3_4
Organize the evaluation of expressions using an abstract syntax tree. To do this, describe the necessary structures and functions that construct an abstract syntax tree during parsing, as well as its recursive traversal and calculation of an arithmetic expression. As a basis for grammar, use the syntax of arithmetic expressions from Lecture 3 (Slide 9):
```
expr -> expr +term | expr - term | term
term -> term * factor | term/factor | factor
factor -> digit | (expr)
```

For understanding, it will be useful to familiarize yourself with examples of solutions to similar [tasks](https://onedrive.live.com/?authkey=%21AOAzUTqvKDJwQak&id=C361FDB06D7F8F4D%2119535&cid=C361FDB06D7F8F4D).


### Lexical Analyzer (lab3_4.l)

- **Number ([0-9]+(.[0-9]+)?):** Recognizes numbers, including decimals, and returns a `NUM` token, while converting the string representation to a `double` type.
- **Operators and Parentheses ([{}+-/*]):** Rules for recognizing and returning appropriate characters representing arithmetic operators and parentheses.
- **End of Line (\n):** Recognizes the end of a line and returns a token indicating the end of the line.
- **Spaces and Tabs ([ \t]):** Ignores spaces and tabs.
- **Any other character (.):** If the lexer cannot recognize the character, the `Errors` function is called, printing an error message.

### Parser (lab3_4.y)

- **AST Structure:** Uses data structures to represent an abstract syntax tree (AST). Nodes can represent numeric values (`'Cons'`) or operators (`'+'`, `'-'`, `'*'`, `'/'`).
- **Semantic Actions:** During parsing, actions are performed to construct the AST and calculate the values. For example, the functions `newast` and `newnum` create AST nodes for operators and numeric values, respectively. The `expcheck` function evaluates the value of the expression represented by the AST.
- **Freeing Memory (freeingmem):** The function recursively frees memory occupied by AST nodes, preventing memory leaks.
- **Main Program (main):** Includes a call to `yyparse` to start the parser. Ends by returning code 0.

### How to use the program:
* Compile the program (since there is a makefile to build this program): `make -f make_lab3_4`
* Run the program: `./lab3_4`
* Enter a mathematical expression.
* 
Also in the makefile it is possible to delete temporary files with the command: `make -f make_lab3_4 clean`

## Detailed description of some parts of the program
### Declaring data structures

```
struct ast {
int nodetype;
struct ast *l;
struct ast *r;
};
struct numvalue {
int nodetype;
double num;
};
```

The `ast` structure represents an abstract syntax tree (AST) node and contains information about the node type (`nodetype`) and pointers to the left (`l`) and right (`r`) subtrees.

The `numvalue` structure represents a numeric value node in the AST and contains the node type (`nodetype`) and the number value (`num`).

### Declaring functions
```
struct ast *newast(int nodetype, struct ast *l, struct ast *r);
struct ast *newnum(double d);
double expcheck(struct ast *);
void freeingmem(struct ast *);
```


- **`newast`:** Creates a new AST node with the given node type, left and right subtrees.
- **`newnum`:** Creates a new node with a numeric value.
- **`expcheck`:** Computes the value of the expression represented by the AST.
- **`freeingmem`:** Frees memory allocated for AST nodes.

### Declaration of types
```
%union {
struct ast *a;
double d;
}
```

Defines the data types that can be returned by the lexical analyzer (`lex`). In this case, type `a` can be a pointer to structure `ast`, and type `d` can be a numeric value (`double`).

### Announcement of tokens

```
%token <d> NUM
%token SUM SUB MUL DIV
%left SUM SUB
%left MUL DIV
```

Defines tokens that can be recognized by a lexical analyzer. `NUM` represents numeric values, and `SUM`, `SUB`, `MUL`, `DIV` represent addition, subtraction, multiplication and division operators. The associativities of operators are indicated.

### Type declaration for expressions

`%type <a> expr`

Indicates that `<a>` (a pointer to an `ast` structure) is an expression type (`expr`) in the parser (`yacc`).

### Description of grammar

```
program: expr { printf("Result: %lf\n", expcheck($1)); freeingmem($1); }
expr: NUM { $$ = newnum($1); }
| expr SUM expr { $$ = newast('+', $1, $3); }
| expr SUB expr { $$ = newast('-', $1, $3); }
| expr MUL expr { $$ = newast('*', $1, $3); }
| expr DIV expr { $$ = newast('/', $1, $3); }
| '(' expr ')' { $$ = $2; }
```

Defines grammar rules for parsing arithmetic expressions. AST nodes are created according to the rules.

### Definition of functions

```
struct ast *newast(int nodetype, struct ast *l, struct ast *r) { ... }
struct ast *newnum(double d) { ... }
double expcheck(struct ast *node) { ... }
void freeingmem(struct ast *node) { ... }
int main() {
yyparse();
return 0;
}
void yyerror(const char *s) {
fprintf(stderr, "Error: %s\n", s);
}
```

- **`newast`:** Creates a new AST node for operators.