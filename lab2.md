# Ru description
### Программа lab2_2.c
Начнем с qsort, так как далеко не во всех ЯП имеется функция сортировки массива
` qsort(arr, arrlen, sizeof(double), compar);`
Эта функция принимает следующие аргументы:
* arr - указатель на начало массива, который нужно отсортировать.
* arrlen - количество элементов в массиве.
* sizeof(double) - размер каждого элемента в массиве в случае нашей программы тип данных double.
* compar - указатель на функцию, которая будет использоваться для сравнения элементов.

> Функция qsort применяет алгоритм сортировки к массиву, используя заданную функцию сравнения. Важно отметить, что qsort сортирует массив без создания дополнительных копий данных.

Функция для работы qsort - compar, что делает она? Сравнивает элементы при сортировке:
```
int compar(const void *a, const void *b){
    double double_a = *((double*)a);
    double double_b = *((double*)b);

    if (double_a == double_b) return 0;
    else if (double_a < double_b) return -1;
    else return 1;
} 
```
В этой функции используется принцип сравнения двух элементов для сортировки. В данном случае, функция принимает два указателя к элементам, которые нужно сравнить. Поскольку массив имеет тип double, мы приводим указатели к типу double с помощью (double*). Функция сначала извлекает значения этих элементов, затем сравнивает их. Если a равно b, возвращается 0. Если a меньше b, возвращается -1. Если a больше b, возвращается 1.

Так же важная особенность создания рандомного массива в C. Я это реализовал с помощью функции randomArr типа double.
```
double* randomArr(int len){
    double* arr = (double*)malloc(len * sizeof(double)); 

    for(int i = 0; i < len; i++){
        arr[i] = (double)rand() / RAND_MAX;
    }

    return arr;
}
```
Казалось бы что интересного, учитывая, что мы просто создаем массив из рандомных чисел, как раз таки вот эта строчка `arr[i] = (double)rand() / RAND_MAX;`, а именно зачем мы делим на этот RAND_MAX? Если бы вы не делили на RAND_MAX при генерации случайных чисел, то значения в массиве arr были бы в диапазоне от 0 до RAND_MAX. Это означает, что случайные числа в массиве могли бы быть в пределах от 0 до очень большого числа. При этом, они не были бы нормализованы в диапазоне от 0 до 1.
___
### Программа lab2_3.c
В main ветке программы, я как обычно попытался использовать функцию для вывода ошибки, а именно:
```
if (file == NULL) {
        printf("ERROR of inputing file 1");
        exit(EXIT_FAILURE);
    }
```
Но оно не работало и выдавало ошибку. Поэтому решил заменить на:
```
if (file == NULL) {
         printf("ERROR of inputing file 1");
         return -1;
    }
```
Разница заключается в том, что return -1; возвращает значение -1 из функции main, тогда как exit(EXIT_FAILURE); завершает выполнение программы с соответствующим кодом выхода. Но все равно не ясно почему выдавало ошибку.
Разберем отдельно цикл
```
while (fscanf(file, "%1000s %lf", items[counter].name, &
     items[counter].price) == 2 && counter < 100) {
        counter++;
    }
```
fscanf(file, "%1000s %lf", item[count].name,  items[counter].price):
* fscanf - это функция, которая считывает данные из файла file по указанному формату. В данном случае, она читает строку и число с плавающей точкой.
* "%1000s %lf" - это строка формата, которая указывает на то, какие данные ожидаются в файле.
* "%1000s" - означает, что ожидается считывание строки (до 1000 символов), которая не содержит пробелов (таким образом, это считается одним словом).
* items[count].name - это адрес, куда будет сохранена считанная строка.
* &items[count].price - это адрес, куда будет сохранено считанное число с плавающей точкой.
* count < 100 - это проверка, чтобы не выйти за пределы массива items. Мы хотим считать не более 100 товаров.

Итак, в результате этого цикла программа будет считывать строки из файла в формате "название_товара цена", где название товара не содержит пробелов, а цена - это число с плавающей точкой. Прочитанные данные сохраняются в массив items. Как только считывание не удалось (например, из-за достижения конца файла или неправильного формата), цикл завершается.

___
### Программа lab2_4.c
Структура для элемента стека
```
struct Node {
    int data;
    struct Node* next;
};
```
Структура для стека
```
struct Stack {
    struct Node* top;
};
```
Инициализации стека
```
struct Stack* createStack() {
    struct Stack* newStack = (struct Stack*)malloc(sizeof(struct Stack));
    if (newStack == NULL) {
        printf("Ошибка выделения памяти для стека\n");
        exit(EXIT_FAILURE);
    }
    newStack->top = NULL;
    return newStack;
}
```
Достаточно понятный алгоритм для функций, но все же, если вам будет не понятно или захотите вникнуть в цепочку моих размышлений предоставлю, описания функций push, pop и peek:
```
void push(struct Stack* stack, int data) {
    struct Node* newNode = createNode(data);
    newNode->next = stack->top;
    stack->top = newNode;
}
```
Эта функция принимает указатель на структуру Stack и значение, которое нужно добавить в стек. Затем новый эл указывает на текущий верхний элемент стека (newNode->next = stack->top), newNode становится верхним элементом стека, в свою очередь указатель top стека обновляется, чтобы указывать на новый верхний элемент (stack->top = newNode). 
```
int pop(struct Stack* stack) {
    if (stack->top == NULL) {
        printf("Stack is free, can't use pop\n");
        exit(EXIT_FAILURE);
    }
    struct Node* temp = stack->top;
    int data = temp->data;
    stack->top = temp->next;
    free(temp);
    return data;
}
```
Эта функция принимает указатель на структуру Stack. Проверяет, пустой стек или нет. Если стек пуст, выводится сообщение об ошибке. После создается временный указатель temp, который указывает на верхний элемент стека. Значение верхнего элемента (data) сохраняется. Указатель top стека обновляется, чтобы указывать на следующий элемент после верхнего. Память, выделенная под верхний элемент, освобождается с помощью free. Затем значение data возвращается.
```
int peek(struct Stack* stack) {
    if (stack->top == NULL) {
        printf("Stack is free, can't use peek\n");
        exit(EXIT_FAILURE);
    }
    return stack->top->data;
}
```
Первые 2 пункта, такие же как и функция pop, после возвращает значение верхнего элемента стека (stack->top->data).
___
### Программа lab2_5.c
Перейдем к 2 по сложности программе, при том первоначально сложность ее состояла ни столько в реализации, а понимания и составления последовательности действий. По техническому заданию нужно было использовать функции из программы lab2_4.c поэтому на функциях: push и pop мы останавливаться не станем, а сразу перейдем к main ветке программы. Первоначально я планировал с помощью дополнительной функции реализовать проверку является ли символ оператором, но все же не стал заполонять функциями программу. Данная часть кода как раз и принимала на себя роль своего рода check'ера:
```
 char c;
    while ((c = fgetc(file)) != EOF) {
        if (isdigit(c)) {
            push(stack, c - '0');
        } else if (c == '+' || c == '-' || c == '*' || c == '/') {
            int operand2 = pop(stack);
            int operand1 = pop(stack);

            switch (c) {
                case '+':
                    push(stack, operand1 + operand2);
                    break;
                case '-':
                    push(stack, operand1 - operand2);
                    break;
                case '*':
                    push(stack, operand1 * operand2);
                    break;
                case '/':
                    push(stack, operand1 / operand2);
                    break;
            }
        }
    }
```
Разберем вопросы возможно возникнувшие при виде данного кода.
if (isdigit(c)) {: Проверяется, является ли считанный символ цифрой. Если c - цифра, то следующее действие - это добавление этой цифры в стек (выполняется с помощью функции push).Так же преобразует символьное представление цифры в числовое значение. Но если c - оператор (+, -, *, /), то переходим к следующему блоку.

`int operand2 = pop(stack);` и `int operand1 = pop(stack);`: Здесь происходит извлечение двух операндов из стека для выполнения арифметической операции. operand2 получает значение верхнего элемента стека (последний добавленный), после он извлекается из стека (с помощью функции pop).

В файле Otchet_lab2.docx представлен один из примеров. Рассмотрим пример с выражением 3 4 * 2 /:
* Программа считывает '3'. Это число, оно помещается в стек.
* Программа считывает '4'. Это число, оно тоже помещается в стек.
* Программа считывает '*'. Это оператор. Программа извлекает два операнда (4 и 3), выполняет операцию умножения (4 * 3 = 12) и помещает результат обратно в cтек.
* Программа считывает '2'. Это число, оно помещается в стек.
* Программа считывает '/'. Это оператор. Программа извлекает два операнда (2 и 12), выполняет операцию деления (12 / 2 = 6) и помещает результат обратно в стек.
* Программа печатает результат, который равен 6.
___
### Программа lab2_6.c
Пожалуй, самая сложная по реализация программа во всей лабораторной работе. Я понимал, что нам понадобятся функции pop, seek и push из ранее написанных программ, поэтому методом простого копирования я добавил их в программу lab2_6.c без изменений о чем очень после пожалел. Спустя часа 2-3 попыток запустить код без ошибок (в частности выдавало ошибку `Stack is free, can't use peek`) я решил заново написать программу, изменив функции.

Сравним отличия функций раннее и теперь, а после уже перейдем к главной ветке программы. Как минимум мы убрали функцию createStack из-за не нужности.
* Функция push в программе первоначально выглядела так:
```
void push(struct Stack* stack, char data) {
    struct Node* newNode = createNode(data);
    newNode->next = stack->top;
    stack->top = newNode;
}
```
* Теперь же она выглядит таким образом:
```
void push(struct Stack** stack, char data) {
    struct Stack* newNode = createNode(data);
    newNode->next = *stack;
    *stack = newNode;
}
```
Различия:
* Основное различие между ними заключается в том, что первая функция ожидает указатель на структуру Stack, а вторая - указатель на указатель на Stack.
* Когда мы обновляем указатель на Stack (*stack = newNode;), эта измененная информация сохраняется в вызывающей функции. В первой функции, где у нас есть только указатель на Stack, изменение этого указателя внутри функции не влияет на вызывающий код.

Для чего нам это?
Для того когда нам нужно обновить указатель на Stack в вызывающей функции, например, когда мы создаем стек внутри функции и хотитим, чтобы он сохранялся после вызова функции. Таким образом, две звездочки ** используются, когда мы хотим иметь возможность изменить указатель из вызываемой функции. Одна звездочка * используется, когда цель получить доступ к значению, на которое указывает указатель.

Следующая функция pop:
* Функция pop ранее
```
char pop(struct Stack* stack) {
    if (stack->top == NULL) {
        printf("Stack is free, can't use pop\n");
        exit(EXIT_FAILURE);
    }
    struct Node* temp = stack->top;
    char data = temp->data;
    stack->top = temp->next;
    free(temp);
    return data;
}
```
Функция pop в программе lab2_6.c
```
char pop(struct Stack** stack) {
    if (*stack == NULL) {
        printf("Stack is free, can't use pop\n");
        exit(EXIT_FAILURE);
    }
    struct Stack* temp = *stack;
    char data = temp->data;
    *stack = temp->next;
    free(temp);
    return data;
}
```
Различия:
* До: мы передаем указатель на структуру Stack в функцию.
* После: мы передаем указатель на указатель на структуру Stack.

Выбор между этими версиями зависит от того, как мы хотим изменить указатель на стек в вызывающей функции. Во второй версии изменения в функции сохраняются в вызывающей функции. Это может быть полезно, когда мы планируем обновить указатель на стек после операции pop.

Перейдем к ветке main, итак:

* `while (infixExpr[i] != '\0')` - Цикл while, будет выполняться до тех пор, пока не будет достигнут конец строки в инфиксном выражении.

* `char c = infixExpr[i];` - Здесь символ из инфиксного выражения, соответствующий текущей позиции, присваивается переменной c.

* `if (isdigit(c)) { printf("%c ", c); }` - Если c является цифрой, то она просто выводится в консоль.

* `else if (c == '+' || c == '-' || c == '*' || c == '/')` - Если c является одним из операторов (+, -, *, /), то происходит обработка внутри этого блока.

* `while (oper != NULL && (peek(oper) == '*' || peek(oper) == '/') && (c == '+' || c == '-'))` - Цикл, проверяющий условия для применения правил приоритета операторов.

* `push(&oper, c);` - Если ни одно из условий в предыдущем блоке не выполнено, то оператор помещается в стек oper.

* `else if (c == '(') { push(&oper, c); }` - Если c является открывающей скобкой, то она также помещается в стек oper.

* `else if (c == ')') { ... }` - Если c является закрывающей скобкой, то происходит обработка внутри этого блока.

* `while (oper != NULL && peek(oper) != '(') { ... }` - Этот цикл извлекает операторы из стека до тех пор, пока не встретится открывающая скобка.

* `pop(&oper);` - Извлечение из стека открывающейся скобки.

* `while (oper != NULL) { printf("%c ", pop(&oper)); }` - вывод операторов.

# Eng description
### lab2_2.c program
Let's start with qsort, since not all JPS have an array sorting function
` qsort(arr, arrlen, sizeof(double), compar);`
This function takes the following arguments:
* arr - pointer to the beginning of the array to be sorted.
* arrlen - the number of elements in the array.
* sizeof(double) - the size of each element in the array in the case of our program, the data type is double.
* compar - pointer to the function that will be used to compare elements.

> The qsort function applies a sorting algorithm to an array using a given comparison function. It is important to note that qsort sorts the array without creating additional copies of the data.

The function for qsort - compar to work, what does it do? Compares elements when sorting:
```
int compar(const void *a, const void *b){
    double double_a = *((double*)a);
    double double_b = *((double*)b);

    if (double_a == double_b) return 0;
    else if (double_a < double_b) return -1;
    else return 1;
} 
```
This function uses the principle of comparing two elements for sorting. In this case, the function takes two pointers to the elements to be compared. Since the array is of type double, we cast pointers to type double using (double*). The function first extracts the values of these elements, then compares them. If a is equal to b, 0 is returned. If a is less than b, -1 is returned. If a is greater than b, 1 is returned.

Also an important feature of creating a random array in C. I implemented this using the randomArr function of the double type.
```
double* randomArr(int len){
    double* arr = (double*)malloc(len * sizeof(double)); 

    for(int i = 0; i < len; i++){
        arr[i] = (double)rand() / RAND_MAX;
    }

    return arr;
}
```
It would seem that it is interesting, given that we are just creating an array of random numbers, just this line `arr[i] = (double)rand() / RAND_MAX;`, namely, why do we divide by this RAND_MAX? If you didn't divide by RAND_MAX when generating random numbers, then the values in the arr array would be in the range from 0 to RAND_MAX. This means that random numbers in the array could be in the range from 0 to a very large number. At the same time, they would not be normalized in the range from 0 to 1.
___
### lab2_3.c program
In the main branch of the program, as usual, I tried to use the function to output an error, namely:
```
if (file == NULL) {
printf("ERROR of inputting file 1");
        exit(EXIT_FAILURE);
    }
```
But it didn't work and gave an error. Therefore, I decided to replace it with:
```
if (file == NULL) {
printf("ERROR of inputting file 1");
         return -1;
    }
```
The difference is that return -1; returns the value -1 from the main function, whereas exit(EXIT_FAILURE); terminates the execution of the program with the corresponding exit code. But it's still not clear why it gave an error.
Let's analyze the cycle separately
```
while (fscanf(file, "%1000s %lf", items[counter].name, &
     items[counter].price) == 2 && counter < 100) {
        counter++;
    }
```
fscanf(file, "%1000s %lf", item[count].name,  items[counter].price):
* fscanf is a function that reads data from the file file in the specified format. In this case, it reads a string and a floating-point number.
* "%1000s %lf" is a format string that indicates what data is expected in the file.
* "%1000s" - means that a string (up to 1000 characters) is expected to be read, which does not contain spaces (so it counts as one word).
* items[count].name is the address where the read string will be saved.
* &items[count].price is the address where the read floating point number will be stored.
* count < 100 is a check not to go beyond the items array. We want to count no more than 100 products.

So, as a result of this cycle, the program will read lines from the file in the format "product name price", where the product name does not contain spaces, and the price is a floating point number. The read data is stored in the items array. As soon as the read failed (for example, due to reaching the end of the file or an incorrect format), the loop ends.

___
### lab2_4.c program
Structure for stack element
```
struct Node {
    int data;
    struct Node* next;
};
```
Structure for the stack
```
struct Stack {
    struct Node* top;
};
```
Stack Initialization
```
struct Stack* createStack() {
    struct Stack* newStack = (struct Stack*)malloc(sizeof(struct Stack));
    if (newStack == NULL) {
printf("Memory allocation error for stack\n");
        exit(EXIT_FAILURE);
    }
    newStack->top = NULL;
    return newStack;
}
```
A fairly clear algorithm for functions, but still, if you do not understand or want to delve into the chain of my thoughts, I will provide descriptions of the push, pop and peek functions:
```
void push(struct Stack* stack, int data) {
    struct Node* newNode = createNode(data);
    newNode->next = stack->top;
    stack->top = newNode;
}
```
This function takes a pointer to the Stack structure and the value to be added to the stack. Then the new el points to the current top element of the stack (newNode->next = stack->top), newNode becomes the top element of the stack, in turn, the top pointer of the stack is updated to point to the new top element (stack->top = newNode). 
```
int pop(struct Stack* stack) {
    if (stack->top == NULL) {
        printf("Stack is free, can't use pop\n");
        exit(EXIT_FAILURE);
    }
    struct Node* temp = stack->top;
    int data = temp->data;
    stack->top = temp->next;
    free(temp);
    return data;
}
```
This function takes a pointer to the Stack structure. Checks whether the stack is empty or not. If the stack is empty, an error message is displayed. After that, a temporary temp pointer is created, which points to the top element of the stack. The value of the top element (data) is saved. The top pointer of the stack is updated to point to the next element after the top one. The memory allocated for the top element is freed using free. Then the data value is returned.
```
int peek(struct Stack* stack) {
    if (stack->top == NULL) {
        printf("Stack is free, can't use peek\n");
        exit(EXIT_FAILURE);
    }
    return stack->top->data;
}
```
The first 2 items, the same as the pop function, after returns the value of the top element of the stack (stack->top->data).
___
### lab2_5.c program
Let's move on to the 2nd complexity of the program, while initially its complexity consisted not so much in implementation, but in understanding and drawing up a sequence of actions. According to the terms of reference, it was necessary to use functions from the lab2_4.c program, therefore, we will not stop at the functions: push and pop, but we will immediately go to the main branch of the program. Initially, I planned to use an additional function to check whether a symbol is an operator, but still did not flood the program with functions. This part of the code just assumed the role of a kind of check'er:
```
 char c;
    while ((c = fgetc(file)) != EOF) {
        if (isdigit(c)) {
            push(stack, c - '0');
        } else if (c == '+' || c == '-' || c == '*' || c == '/') {
            int operand2 = pop(stack);
            int operand1 = pop(stack);

            switch (c) {
                case '+':
                    push(stack, operand1 + operand2);
                    break;
                case '-':
                    push(stack, operand1 - operand2);
                    break;
                case '*':
                    push(stack, operand1 * operand2);
                    break;
                case '/':
                    push(stack, operand1 / operand2);
                    break;
            }
        }
    }
```
Let's analyze the questions that may have arisen at the sight of this code.
if (isdigit(c)) {: It is checked whether the read character is a digit. If c is a digit, then the next action is to add this digit to the stack (performed using the push function).It also converts the symbolic representation of a digit into a numeric value. But if c is an operator (+, -, *, /), then we move on to the next block.

`int operand2 = pop(stack);` and `int operand1 = pop(stack);`: Here two operands are extracted from the stack to perform an arithmetic operation. operand2 gets the value of the top element of the stack (the last one added), after it is extracted from the stack (using the pop function).

In the file Otchet_lab2.docx one of the examples is presented. Consider an example with the expression 3 4 * 2 /:
* The program reads '3'. This is a number, it is placed on the stack.
* The program reads '4'. This is a number, it is also placed on the stack.
* The program reads '*'. This is the operator. The program extracts two operands (4 and 3), performs a multiplication operation (4 * 3 = 12) and puts the result back on the stack.
* The program reads '2'. This is a number, it is placed on the stack.
* The program reads '/'. This is the operator. The program extracts two operands (2 and 12), performs a division operation (12/2 = 6) and puts the result back on the stack.
* The program prints the result, which is 6.
___
### lab2_6.c program
Perhaps the most difficult program to implement in all laboratory work. I understood that we would need the pop, seek and push functions from previously written programs, so by simply copying them, I added them to the lab2_6.c program without changes, which I regretted very much later. After 2-3 hours of trying to run the code without errors (in particular, it gave the error `Stack is free, can't use peek`) I decided to re-write the program by changing the functions.

Let's compare the differences between the functions earlier and now, and then we'll move on to the main branch of the program. At a minimum, we removed the createStack function because it was unnecessary.
* The push function in the program originally looked like this:
```
void push(struct Stack* stack, char data) {
struct Node* newNode = createNode(data);
newNode->next = stack->top;
stack->top = newNode;
}
```
* Now it looks like this:
```
void push(struct Stack** stack, char data) {
struct Stack* newNode = createNode(data);
newNode->next = *stack;
*stack = newNode;
}
```
Differences:
* The main difference between them is that the first function expects a pointer to a Stack structure, and the second one expects a pointer to a Stack pointer.
* When we update the pointer to Stack (*stack = newNode;), this changed information is stored in the calling function. In the first function, where we only have a pointer to Stack, changing this pointer inside the function does not affect the calling code.

Why do we need this?
In order for when we need to update the Stack pointer in the calling function, for example, when we create a stack inside a function and want it to be saved after calling the function. Thus, two asterisks ** are used when we want to be able to change the pointer from the function being called. A single asterisk * is used when the target is to access the value pointed to by the pointer.

Next pop function:
* Pop function previously
```
char pop(struct Stack* stack) {
if(stack->top == NULL) {
printf("Stack is free, can't use pop\n");
exit(EXIT_FAILURE);
}
struct Node* temp = stack->top;
char data = temp->data;
stack->top = temp->next;
free(temp);
return data;
}
```
The pop function in the lab2_6.c program 
```
char pop(struct Stack** stack) {
if (*stack == NULL) {
printf("Stack is free, can't use pop\n");
exit(EXIT_FAILURE);
}
struct Stack* temp = *stack;
char data = temp->data;
*stack = temp->next;
free(temp);
return data;
}
```
Differences:
* Before: We pass a pointer to the Stack structure to the function.
* After: we pass a pointer to a pointer to the Stack structure.

The choice between these versions depends on how we want to change the stack pointer in the calling function. In the second version, changes to the function are saved in the calling function. This can be useful when we plan to update the pointer to the stack after the pop operation.

Let's move on to the main branch, so:

* `while (infixExpr[i] != '\0')` - while loop, will be executed until the end of the string in the infix expression is reached.

* `char c = infixExpr[i];` - Here the character from the infix expression corresponding to the current position is assigned to the variable c.

* `if (isdigit(c)) { printf("%c", c); }` - If c is a digit, then it is simply output to the console.

* `else if (c == '+' || c == '-' || c == '*' || c == '/')` - If c is one of the operators (+, -, *, /), then the processing takes place inside this block.

* `while (oper != NULL && (peek(oper) == '*' || peek(oper) == '/') && (c == '+' || c == '-'))` is a loop that checks the conditions for applying operator precedence rules.

* `push(&oper, c);` - If none of the conditions in the previous block is met, then the operator is placed on the oper stack.

* `else if (c == '(') { push(&oper, c); }` - If c is an opening parenthesis, then it is also placed on the oper stack.

* `else if (c == ')') { ... }` - If c is a closing parenthesis, then processing takes place inside this block.

* `while (oper != NULL && peek(oper) != '(') { ... }` - This loop extracts operators from the stack until an opening parenthesis is encountered.

* `pop(&oper);` - Extraction of the opening bracket from the stack.

* `while (oper != NULL) { printf("%c ", pop(&oper)); }` - operator output