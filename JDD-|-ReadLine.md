## Задача
Задание состоит в том, чтобы реализовать свой класс BufferedReader и метод ```char[] readLine()``` и ```boolean hasNext()```. 

## Мотивация
Нам нужна обертка над другим экземпляром Reader, которая принимает в конструктор. Задача обертки (декоратора) состоит в том, что он оборачивает экземпляры классов, которые наследуют абстрактный класс Reader (например CharArrayReader, FileReader и т.д.) и добавляет какую-то дополнительную свою функциональность на базе переданого экземпляра Reader, в нашем случае это возможность читать с IO не только посимвольно, а и построчно через нащ новый метод readLine(). 

Стандартный CharArrayReader имеет для чтения только метод ```int read()```, который умеет считывать только посимвольно и метод ```int read(char b[], int off, int len)``` который считывает последовательный кусок символов (размер куска символов, который мы хотим считать за раз указывается нами в len). 

Например, если мы хотим считать первую строчку из файла или иного источника со следующим содержимым: 

```
Howdy, stranger!
This is Hauser.
```

То, если мы начнем считывать входящий поток байтов, который если логически представить в виде строки будет ```"Howdy, stranger!\nThis is Hauser."```, или этот же поток байтов в виде массива символов будет ```['H', 'o', 'w', 'd', 'y', ',', ' ', 's', 't', 'r', 'a', 'n', 'g', 'e', 'r', '!', 
'\n', 'T', 'h', 'i', 's', ' ' , 'i', 's', ' ' , 'H', 'a', 'u', 's', 'e', 'r', '.']```, то нам придется вручную вызывать у него метод int read() столько раз, сколько символов до первого попавшегося символа '\n' или дергать метод int read() в цикле до тех пор пока не встретим '\n'. Метод int read(char b[], int off, int len) мы не можем использовать, потому что не знаем когда нам может попасться перенос строки (использовать len размером 1 нет смысла, так как это будет аналогично вызову метода посимвольного считываня int read(), а если мы укажим len как 2, то можем и вовсе пропустить символ переноса строчки когда придет строка вида "\n\n\n\n").

Пример посимвольного считывания:
```Java
var text = new String("Howdy, stranger!\nThis is Hauser.");
final var bytes = text.getBytes(StandardCharsets.UTF_8);
var reader = new InputStreamReader(new ByteArrayInputStream(bytes));

var sb = new StringBuilder();
char ch;

while ('\n' != (ch = (char) reader.read())) {
	sb.append(ch);
}

System.out.println(Arrays.toString(sb.toString().toCharArray())); // ['H', 'o', 'w', 'd', 'y', ',', ' ', 's', 't', 'r', 'a', 'n', 'g', 'e', 'r', '!']
```

Мы же хотим создать класс StdBufferedReader c методом readLine(), который скроет от пользователя всю работу с символами и циклами. Пользователь хочет передать источник (reader), и получать при каждом вызове readLine следующую строчку до тех пор пока источник не скажет, что данных больше нет:

```Java
var text = new String("Howdy, stranger!\nThis is Hauser.");
final var bytes = text.getBytes(StandardCharsets.UTF_8);
var reader = new InputStreamReader(new ByteArrayInputStream(bytes));

var bufferedReader = new StdBufferedReader(reader);
var result = bufferedReader.readLine();

System.out.println(result); // ['H', 'o', 'w', 'd', 'y', ',', ' ', 's', 't', 'r', 'a', 'n', 'g', 'e', 'r', '!']

result = bufferedReader.readLine();
System.out.println(result); // ['T', 'h', 'i', 's', ' ' , 'i', 's', ' ' , 'H', 'a', 'u', 's', 'e', 'r', '.']

result = bufferedReader.readLine();
System.out.println(Arrays.toString(result)); // []

result = bufferedReader.readLine();
System.out.println(Arrays.toString(result)); // []

```

Как видите, как только новых строчек в источнике уже нет, readLine() будет возвращать при последующих вызовах пустой массив символов. Если пользователь вашего класса захочет прочитать все строчки в источнике и остановиться как только они закончились (потому что дальше читать бессмыслено) то ему придется проверять, что результат вызова метода readLine() не равен []. Для удобства пользователя нужно добавить метод ```boolean hasNext()```, который будет возвращать true/false в зависимости от того есть ли еще строчки в источнике или нет.

```Java
var text = new String("Howdy, stranger!\nThis is Hauser.");
final var bytes = text.getBytes(StandardCharsets.UTF_8);
var reader = new InputStreamReader(new ByteArrayInputStream(bytes));

var bufferedReader = new StdBufferedReader(reader);
bufferedReader.hasNext(); // true
var result = bufferedReader.readLine();

System.out.println(result); // ['H', 'o', 'w', 'd', 'y', ',', ' ', 's', 't', 'r', 'a', 'n', 'g', 'e', 'r', '!']

bufferedReader.hasNext(); // true
bufferedReader.hasNext(); // true
result = bufferedReader.readLine();
System.out.println(result); // ['T', 'h', 'i', 's', ' ' , 'i', 's', ' ' , 'H', 'a', 'u', 's', 'e', 'r', '.']

result = bufferedReader.readLine();
System.out.println(Arrays.toString(result)); // []

bufferedReader.hasNext(); // false
```

```Java
var text = new String("Howdy, stranger!\nThis is Hauser.");
final var bytes = text.getBytes(StandardCharsets.UTF_8);
var reader = new InputStreamReader(new ByteArrayInputStream(bytes));

var bufferedReader = new StdBufferedReader(reader);

while (bufferedReader.hasNext()) {
  System.out.println(bufferedReader.readLine());
}
//Howdy, stranger!
//This is Hauser.
```

## Подсказки по одному из возможных подходов к решению

Скелет нашего класса StdBufferedReader выглядит следующим образом:

```Java
public class StdBufferedReader implements Closeable {
  
    public StdBufferedReader(Reader reader, int bufferSize) {}
    public StdBufferedReader(Reader reader) {}

    // Returns true if there is something to read from the reader. 
    // False if nothing is there
    public boolean hasNext() throws IOException {}

    // Returns a line (everything till the next line)
    public char[] readLine() throws IOException {}

    // Closing
    public void close() throws IOException {}
}
```
### Работа с ресурсами и метод close

Типичное приложение Java управляет несколькими типами ресурсов, такими как файлы, потоки, сокеты и соединения с базами данных. В нашем случае, наш класс-обертка StdBufferedReader в конструкторе принимает экземпляр класса Reader, с которым и будет непосредственно работать, чтобы считывать символы. Экземпляр класса Reader в свою очередь тоже оборачивает какой-то ресурс, но более низкоуровневый, это может быть файл, сокет для сетевого соединения, или что-то другое, который он читает побайтово или кусками байтов. Этот ресурс "открывается" для чтения, как только мы создаем экземпляр нашего класса StdBufferedReader, потому что мы оборачиваем класс в конструкторе, который где-то глубоко в себе хранит дескриптор на ресурс. 

По правилам в Java при работе с ресурсами, мы должны после "открытие" ресурса для работы, позволить его также "закрывать" после окончания работы. Для этого мы должны заимплементить интерфейс Closable. Этот интерфейс обязывает нас реализовать метод ```void close() throws IOException {}```, в котором нам нужно будет приказать экземпляру абстрактного класса Reader закрыть этот ресурс. 

[Подробнее о том как правильно освобождать ресурсы в Java и о конструкции try-with-resources](https://habr.com/ru/post/178405/)  
[Видео о работе try с ресурсами и AutoClosable](https://www.youtube.com/watch?v=aHO60SmsfJA)

### Внутреннее состояние и дополнительные методы
В этом подходе нам понадобится как минимум 3 поля класса:
* Буффер в виде массива символов char[], который мы будем заполнять теми символами, которые получаем из Reader. Назовем его ```buffer```. Размер буфера, если он не передан через конструктор явно, можно выбрать произвольный.
* Указатель(курсор) буффера типа int, c помощью которого мы будем перемещать по буфферу при считывании символов в нем. Он хранит индекс, по которому мы последний раз считывали с буффера. Назовем его ```bufferCursor``` со значением по умолчанию 0
* Счетчик, который считает количество считаных символов из Reader за все время жизни класса StdBufferedReader. Для чего он нужен будет рассказано ниже. Назовем его ```charCount``` и выберем тип int, или целочисленный тип побольше.

А также отдельный метод, назовем его к примеру ```fill``` с сигнатурой ```private void fill()```, задача которого при вызове будет заполнять буфер очередной партией чаров с помощью метода read класса Reader (```reader.read(buffer, 0, buffer.length)```), и если были какие-то новые чары (после выполнения чтения потока при помощи метода read), то обнуляет курсор буффера и обновляет счетчик charCount. 

### Метод readLine
Задача этого метода возвращать строчку в виде массива символов char[]. Если строчки пустые, то соответственно, он возвращать будет просто пустой массив без единого элемента.

TODO


### Метод hasNext
В одном из подходов, для реализации этого метода и успешного прохождения тестов, нужно прочитать о работе метода ready в классе Reader, а также подумать в каком положении должен находиться bufferCursor, чтобы это сигнализировало о том, что мы можем продолжать считывать строки. Его можно реализовать и по другому, через собственные поля-флаги, которые вы будете проставлять в readLine. Выбор за вами.


## Дополнительные ньюансы, на которые нужно обратить внимание  
1. Строчки разделяется друг от друга в разных операционных системах по разному.  
Если вы запускаете свою программу в Windows, то новая строчка следует после комбинации \r\n,а в Linux только \n. Поэтому, если вы читаете следующее содержимое файла c двумя строчками (lines)
```
Howdy, stranger!
This is Hauser.
```
В Linux это будет одна строка (string) ```"Howdy, stranger!\nThis is Hauser."```, а в Windows ```"Howdy, stranger!\r\nThis is Hauser."```, но с разными разделителями строк.

2. Строка "\n\n\n\n" представляет собой 5 пустых строчек, разделенных между собой \n

3. Наш класс не должен позволять создавать буффер с 0 или отрицательным значением, а также работа класса StdBufferedReader будет невозможна, если нам передадут null вместо экземпляра класса Reader 

Осталось только закодить!

[[images/happy_coder.gif]]