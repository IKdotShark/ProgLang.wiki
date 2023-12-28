# RU description
## Установка и использование компилятора
Первое разберемся, как компилировать и использовать код на lc-3. Рассмотрим самые легкие варианты использования и установки. 
1. Использовать [онлайн-компилятор](https://wchargin.com/lc3web). 
2. Установить компилятор в виде приложения. Скачиваем [LC3Tools-2.0.2.AppImage](https://github.com/chiragsakhuja/lc3tools/releases/download/v2.0.2/LC3Tools-2.0.2.AppImage). Когда загрузится заходим в свойства и ставим галочку "Разрешить выполнение файла как программы".

![свойства LC3tools](https://media.discordapp.net/attachments/1090996280714604547/1183439978454331392/2023-12-10_21-07-08.png?ex=6588575e&is=6575e25e&hm=7ab5c7def0a91957f3cfd1ff401ea74c72a3be5968a75535d1cab99eefcd0615&=&format=webp&quality=lossless)

После запустить программу двойным кликом.

![Editor](https://media.discordapp.net/attachments/1090996280714604547/1183441218609356850/2023-12-10_21-12-29.png?ex=65885885&is=6575e385&hm=23c3bdf6533afefb70e8b45c52f7d6e9c7bfb465b9e4a079c59b389e821bf900&=&format=webp&quality=lossless&width=1206&height=660)

Когда программу написана выбираем assamble or convert. После заходим в simulator.
![Simulator](https://media.discordapp.net/attachments/1090996280714604547/1183441957754773526/2023-12-10_21-15-20.png?ex=65885936&is=6575e436&hm=04a2606bbff19197e3db1635f700295b6a982360a640b710081f021dc4c0e3c8&=&format=webp&quality=lossless&width=1202&height=660)

Загружаем сюда полученный файл после компиляции вида *.obj и запускаем программу.

Для выполнения работ будет полезна документация к LC3, что у мне удалось найти [LC3 Assembly Language Manual](https://people.cs.georgetown.edu/~squier/Teaching/HardwareFundamentals/LC3-trunk/docs/LC3-AssemblyManualAndExamples.pdf).

## lab4_2

Кратко разберем программу на lc-3
```
.ORIG x3000

START   
        LEA R0, INPUTING    
        PUTS
        LEA R1, BUFFER        
        ADD R2, R1, #0        

READ    
        GETC                   
        OUT                    
        ADD R4, R0, #-10       
        BRz PRINT              
        STR R0, R2, #0         
        ADD R2, R2, #1         
        BRnzp READ            

PRINT   
        LEA R0, BUFFER       
        PUTS
        
HALT

INPUTING .STRINGZ "Enter a string: "
BUFFER    .BLKW  #80

.END
```
1. `.ORIG x3000`: Устанавливает начальный адрес программы в памяти по адресу 0x3000.
2. `START` Метка, обозначающая начало выполнения программы.
3. `LEA R0, INPUTING` Загружает адрес строки "Enter a string: " в регистр R0.
4. `PUTS`: Выводит строку, на которую указывает R0, на экран.
5. `LEA R1, BUFFER`: Загружает адрес буфера (памяти) в регистр R1.
6. `ADD R2, R1, #0`: Инициализирует R2 значением R1 (адрес буфера).
7. `READ`: Начало цикла чтения символов.
8. `GETC`: Считывает один символ с клавиатуры и сохраняет его ASCII-код в регистр R0.
9. `OUT`: Выводит символ на экран.
10. `ADD R4, R0, #-10`: Вычитает из R0 значение 10. Если результат равен нулю, то это означает символ новой строки ('\n'), и программа переходит к метке PRINT.
11. `BRz PRINT`: Если R4 равно нулю (введен символ новой строки), переходит к метке PRINT.
12. `STR R0, R2, #0`: Сохраняет символ в буфер по адресу, указанному в R2.
13. `ADD R2, R2, #1`: Увеличивает адрес буфера.
14. `BRnzp READ`: Бесусловный переход к READ.
15. `PRINT`: Метка, обозначающая начало вывода введенной строки.
16. `LEA R0, BUFFER`: Загружает адрес буфера в R0.
17. `PUTS`: Выводит содержимое буфера на экран.
18. `HALT`: Программа завершает свое выполнение.
19. `INPUTING .STRINGZ "Enter a string: ": Определение строки "Enter a string: "` и завершающий символ строки ('\0').
20. `BUFFER .BLKW #80`: Определение буфера (памяти) размером 80 байт для хранения введенной строки.
21. `.END`: Конец программы.

## lab4_3

Сортировка десяти трехзначных чисел в порядке возрастания.
1. **Ввод чисел (INPUT):**
    - Программа начинается с ввода строки приглашения и примера использования (`FIRSTPROMPT`, `SPACE`, `SAMPLE`).
    - Используется инструкция `IN` для ввода символов с клавиатуры.
    - Затем происходит обработка введенных символов для формирования трехзначных чисел (используются константы `HUNDRED`, `TEN`, `HEXN48` для вычислений).
2. **Сортировка методом пузырька (BUBBLESORT):**
    - Программа использует алгоритм сортировки пузырьком для упорядочивания введенных чисел.
    - Цикл `OUTLOOP` и `INLOOP` выполняют обмен соседних чисел, если они расположены в неправильном порядке. Автоматический обмен (`AUTOSWAP`) происходит, если текущее число больше следующего.
3. **Вывод исходных и отсортированных чисел (PRODLOOP):**
    - Программа выводит приглашение и входные числа перед сортировкой.
    - Цикл `RESLOOP` выполняет ввод и вывод для отсортированных чисел.
    - Выполняется преобразование чисел в строки с использованием констант `HEX48`.
4. **Остановка (HALT):**
    - Программа завершается командой `HALT`.
5. **Константы и адреса (DATA SECTION):**
    - Определены константы для удобного использования (например, `HEXN48`, `HUNDRED`, `TEN`).
    - Заданы адреса для хранения данных (`POINTER`, `IOCOUNTER`, `FIRSTNUM`, `SECONDNUM`, `THIRDNUM`).

Ввод осуществляется в виде:
1. Принимает на вход 1 цифру
2. Число состоит из 3 цифр в любом исходе, если мы хотим ввести 5 мы должны ввести последовательно (0 0 5), где пробелы новая строка в консоли ввода.
3. После 3 цифры объединяются в число, а дальше попадает в массив.

## lab4_4
1. `LEA R0, PROMPT`: Загружает адрес строки "Enter 10 numbers in line (0-9):" в регистр R0.
2. `PUTS`: Выводит строку на экран.
3. `LEA R1, NUMBERS`: Загружает адрес массива NUMBERS (массив, в который будут сохранены введенные числа) в регистр R1.
4. `LEA R4, CONSTATEXP`: Загружает адрес массива CONSTATEXP (массив для сохранения результатов выражения (число - 48)) в регистр R4.
5. `LD R2, COUNT`: Загружает начальное значение счетчика в регистр R2.
6. `READ`: Начало цикла чтения введенных чисел.
7. `GETC`: Считывает один символ с клавиатуры и сохраняет его ASCII-код в регистр R0.
8. `OUT`: Выводит символ на экран.
9. `STR R0, R4, #0`: Сохраняет ASCII-код в массив CONSTATEXP.
10. `ADD R4, R4, #1`: Увеличивает адрес массива CONSTATEXP.
11. `LD R3, NEG48`: Загружает значение -48 в регистр R3.
12. `ADD R0, R0, R3`: Преобразует ASCII-код введенного символа в число и сохраняет в массив NUMBERS.
13. `STR R0, R1, #0`: Сохраняет число в массив NUMBERS.
14. `ADD R1, R1, #1`: Увеличивает адрес массива NUMBERS.
15. `ADD R2, R2, #-1: Уменьшает значение счетчика.
16. `BRp READ`: Если значение счетчика положительное, продолжает цикл чтения.
17. `LEA R1, NUMBERS`: Загружает адрес массива NUMBERS в регистр R1.
18. `LD R2, COUNT`: Загружает значение счетчика в регистр R2.
19. `SORTLOOP`: Начало цикла сортировки чисел.
20. `LD R4, COUNT`: Загружает значение счетчика в регистр R4.
21. `ADD R4, R4, #-1`: Уменьшает значение счетчика.
22. `LEA R3, NUMBERS`: Загружает адрес массива NUMBERS в регистр R3.
23. `INLOOP`: Внутренний цикл сравнения и обмена чисел.
24. `LDR R0, R3, #0`: Загружает первое число для сравнения.
25. `LDR R1, R3, #1`: Загружает второе число для сравнения.
26. `NOT R5, R1`: Инвертирует биты R1.
27. `ADD R5, R5, #1`: Добавляет 1 к инвертированным битам, получая двоичное представление -R1.
28. `ADD R5, R0, R5`: Складывает R0 и -R1.
29. `BRn SWAP`: Если R0 меньше -R1, переходит к метке SWAP.
30. `STR R1, R3, #0`: Обмен значений: сохраняет второе число вместо первого.
31. `STR R0, R3, #1`: Сохраняет первое число вместо второго.
32. `SWAP`: Метка, обозначающая обмен значений.
33. `ADD R3, R3, #1`: Увеличивает адрес массива.
34. `ADD R4, R4, #-1`: Уменьшает значение счетчика.
35. `BRp INLOOP`: Если значение счетчика положительное, продолжает внутренний цикл.
36. `ADD R2, R2, #-1`: Уменьшает значение счетчика внешнего цикла.
37. `BRp SORTLOOP`: Если значение счетчика внешнего цикла положительное, продолжает внешний цикл сортировки.
38. `LD R0, NEWLINE`: Загружает значение новой строки в регистр R0.
39. `OUT`: Выводит символ новой строки на экран.
40. `LEA R1, ORIGINAL`: Загружает адрес массива ORIGINAL в регистр R1.
41. `LD R2, COUNT`: Загружает значение счетчика в регистр R2.
42. `OUTCONSTATEXP`: Начало цикла вывода массива CONSTATEXP.
43. `LDR R0, R1, #0`: Загружает ASCII-код числа из массива CONSTATEXP.
44. `OUT`: Выводит символ на экран.
45. `ADD R1, R1, #1`: Увеличивает адрес массива CONSTATEXP.
46. `ADD R2, R2, #-1`: Уменьшает значение счетчика.
47. `BRp OUTCONSTATEXP`: Если значение счетчика положительное, продолжает цикл вывода.
48. `LD R0, NEWLINE`: Загружает значение новой строки в регистр R0.
49. `OUT`: Выводит символ новой строки на экран.
50. `LEA R1, NUMBERS`: Загружает адрес массива NUMBERS в регистр R1.
51. `LD R2, COUNT`: Загружает значение счетчика в регистр R2.
52. `OUTNUMBERS`: Начало цикла вывода массива NUMBERS.
53. `LDR R0, R1, #0`: Загружает число из массива NUMBERS.
54. `LD R3, POS48`: Загружает значение 48 в регистр R3.
55. `ADD R0, R0, R3`: Преобразует число в ASCII-код.
56. `OUT`: Выводит символ на экран.
57. `ADD R1, R1, #1`: Увеличивает адрес массива NUMBERS.
58. `ADD R2, R2, #-1`: Уменьшает значение счетчика.
59. `BRp OUTNUMBERS`: Если значение счетчика положительное, продолжает цикл вывода.
60. `HALT`: Программа завершает свое выполнение.
61. `PROMPT .STRINGZ "Enter 10 numbers in line (0-9):"`: Определение строки-приглашения.
62. `NUMBERS .BLKW 10`: Определение массива для хранения введенных чисел.
63. `CONSTATEXP .BLKW 10`: Определение массива для хранения результатов выражения (число - 48).
64. `COUNT .FILL #10`: Начальное значение счетчика.
65. `NEG48 .FILL #-48`: Значение -48 для преобразования ASCII-кода в число.
66. `POS48 .FILL #48`: Значение 48 для преобразования числа в ASCII-код.
67. `NEWLINE .FILL x000A`: Значение новой строки.

# ENG description
## Installing and using the compiler
First, let's figure out how to compile and use lc-3 code. Let's look at the easiest options.
1. Use [online compiler](https://wchargin.com/lc3web).
2. Install the compiler as an application. Download [LC3Tools-2.0.2.AppImage](https://github.com/chiragsakhuja/lc3tools/releases/download/v2.0.2/LC3Tools-2.0.2.AppImage). When it loads, go to properties and check the box "Allow file execution as a program."

![LC3tools properties](https://media.discordapp.net/attachments/1090996280714604547/1183439978454331392/2023-12-10_21-07-08.png?ex=6588575e&is=6575e25e&hm=7ab5c7def0a91957f3cfd1ff401ea74c72a3be5968a75535d1cab99eefcd0615&=&format=webp&quality=lossless)

Then launch the program by double clicking.

![Editor](https://media.discordapp.net/attachments/1090996280714604547/1183441218609356850/2023-12-10_21-12-29.png?ex=65885885&is=6575e385&hm=23c3bdf6533afefb70e8b45c52f7d6e9c7bfb465b9e4a079c59b389e821bf900&=&format=webp&quality=lossless&width=1206&height=660 )

When the program is written, select assembly or convert. Then we go to the simulator.
![Simulator](https://media.discordapp.net/attachments/1090996280714604547/1183441957754773526/2023-12-10_21-15-20.png?ex=65885936&is=6575e436&hm=04a2606bbff19197e3db1635f700295b6a982360a640b710081f021dc4c0e3c8&=&format=webp&quality=lossless&width=1202&height=660 )

We upload the resulting file here after compilation in the form *.obj and run the program.

To carry out the work, documentation for LC3 will be useful, which I managed to find [LC3 Assembly Language Manual](https://people.cs.georgetown.edu/~squier/Teaching/HardwareFundamentals/LC3-trunk/docs/LC3-AssemblyManualAndExamples.pdf).

lab4_2

Let's briefly analyze the LC-3 program:
```
.ORIG x3000
LOOP
	IN
	TRAP x21
	BRnzp LOOP  
OUTLOOP 
HALT 
.END
```

1. `LOOP: IN`: The `IN` operation within the `LOOP` function reads a character from the input and stores it in register `R0`.
2. `TRAP x21`: This instruction performs a system call using the TRAP vector `x21`. In this case, `x21` corresponds to the `OUT` command, which outputs the content of register `R0` to the output device.
3. `BRnzp LOOP`: This is an unconditional branch to the `LOOP` label. The program returns to the beginning of the loop and repeats the input and output.
4. `OUTLOOP HALT`: This is the `OUTLOOP` label, followed by the `HALT` instruction. When the program reaches this point, it stops.

Thus, the program endlessly reads characters from the input and outputs them to the output device, creating an infinite input and output loop. The program only terminates when it receives the `HALT` command.

## lab4_3

Sorting ten three-digit numbers in ascending order.
1. **Input of Numbers (INPUT):**
    - The program starts with inputting a prompt and usage example string (`FIRSTPROMPT`, `SPACE`, `SAMPLE`).
    - The `IN` instruction is used to input characters from the keyboard.
    - Then, the entered characters are processed to form three-digit numbers (constants `HUNDRED`, `TEN`, `HEXN48` are used for calculations).
2. **Bubble Sort Algorithm (BUBBLESORT):**
    - The program uses the bubble sort algorithm to order the entered numbers.
    - The `OUTLOOP` and `INLOOP` loops perform swaps between adjacent numbers if they are in the wrong order. Automatic swapping (`AUTOSWAP`) occurs if the current number is greater than the next one.
3. **Output of Original and Sorted Numbers (PRODLOOP):**
    - The program outputs prompts and input numbers before sorting.
    - The `RESLOOP` loop performs input and output for the sorted numbers.
    - Conversion of numbers to strings is done using constants like `HEX48`.
4. **Halt (HALT):**
    - The program ends with the `HALT` command.
5. **Constants and Addresses (DATA SECTION):**
    - Constants are defined for convenient use (e.g., `HEXN48`, `HUNDRED`, `TEN`).
    - Addresses are specified for data storage (`POINTER`, `IOCOUNTER`, `FIRSTNUM`, `SECONDNUM`, `THIRDNUM`).

Input is provided as follows:
1. Accepts 1 digit as input.
2. The number consists of 3 digits in any order. To input 5, you must enter sequentially (0 0 5), where spaces indicate a new line in the input console.
3. After 3 digits, they are combined into a number, which then goes into the array.