# Ru description
Для компиляции требуется flex, gcc, bison, в директории [ProgLang](https://github.com/IKdotShark/ProgLang) находится makefile с помощью которого можно установить все необходимое.
Достаточно находясь в директории с этим фалом прописать `make install`. 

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