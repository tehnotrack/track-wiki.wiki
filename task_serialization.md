##Задача
### Сериализация объектов в Java

10 + 5 баллов

JsonWriter.java

Научиться сериализовать Java-object в JSON

```java

class JsonWriter {
    public static String toJson(@Nullable Object object) {
      ...
    }

}


public class Transaction {
    long transactionId;
    long senderId;
    long receiverId;
    long amount;
}

// to Json
// {"transactionId":1, "senderId":1234, "receiverId":3456, "amount":100}
```


1) Чтобы распечатать объект, нужно знать его внутреннюю структуру, для этого нужно получить его Class-объект:
java.lang.Class с помощью Object#getClass()

Получить поля класса можно с помощью Class#getDeclaredFields()

Приватные поля недоступны, нужно изменить в рантайм их accessibility: Field#setAccessible(boolean)


2) Вторая часть задачи. Обработать аннотации, которые могут менять дефолтное поведение JsonWriter
* JsonNullable - сериализовать поле даже если оно null (писать "null")
* SerializedTo - вместо имени поля из кода Field#getName() брать значение из аннотации для этого поля

Для получения аннотаций использовать
Class#getAnnotation(Class) / Field#getAnnotation(Class)


