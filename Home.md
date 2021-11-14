Welcome to the java_cheatsheet wiki!

## Пререквизиты

1. Java -- строго типизированный объектно-ориентированный язык программирования, разработанный компанией Sun Microsystems.
2. Java documentation -- [https://docs.oracle.com/en/java/index.html](https://docs.oracle.com/en/java/index.html)
3. Java версии -- [история развития Java.](https://ru.wikipedia.org/wiki/%D0%98%D1%81%D1%82%D0%BE%D1%80%D0%B8%D1%8F_%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D0%B9_Java_SE)
4. javac -- компилятор Java, переводящий код исходного файла в байт-код.
5. Java Virtual Machine (JVM) -- виртуальная машина Java, исполняющая байт-код файлов .jar и .class.
6. Java Class Library (JCL) -- набор динамически загружаемых библиотек, которые JVM может вызывать во время выполнения Java приложения.
7. Java Runtime Environment (JRE) -- минимальная среда виртуальной машины, необходимая для исполнения программы. Включает JVM и JCL.
8. Java Development Kit (JDK) -- комплект разработчика Java приложений (от Oracle Corporation). Включает в себя javac, JCL, JRE, документацию, примеры и утилиты. В состав JDK не входит интегрированная среда разработки (IDE) на Java. Доступны полные исходные тексты JDK, включая исходные тексты javac -- opensource проект [OpenJDK](https://openjdk.java.net/).
9. Список пакетов Java -- [https://docs.oracle.com/javase/8/docs/api/](https://docs.oracle.com/javase/8/docs/api/)
10. java.lang -- основной пакет Java.

## 1. Основы объектного подхода (ОП)

1. Абстракция -- это общие, наиболее существенные характеристики решаемой задачи. Например, задача создать модель работы компьютера. Абстракция -- язык ассемблера -- абстракция низшего уровня от компьютера. Повышение абстракции -- создание более высокоуровневых языков.