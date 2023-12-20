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

LOOP
	IN
	TRAP x21
	BRnzp LOOP
OUTLOOP
HALT
.END
```

1. `LOOP: IN`: Операция из функции `LOOP` `IN` считывает символ с ввода и сохраняет его в регистр `R0`.
2. `TRAP x21`: Эта инструкция выполняет системный вызов с использованием TRAP-вектора `x21`. В данном случае, `x21` соответствует команде `OUT`, которая выводит содержимое регистра `R0` на устройство вывода.
3. `BRnzp LOOP`: Это безусловный переход к метке `LOOP`. Программа возвращается к началу цикла и повторяет ввод и вывод.
4. `OUTLOOP HALT`: Это метка `OUTLOOP`, за которой следует инструкция `HALT`. Когда программа достигает этой точки, она останавливается.

Таким образом, программа бесконечно считывает символы с ввода и выводит их на устройство вывода, что создает бесконечный цикл ввода и вывода. Программа завершает свою работу только при получении команды `HALT`.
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