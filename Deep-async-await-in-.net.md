## Sync vs Async

In synchronous programming, operations are executed one after the other, and each operation must complete before the next one begins.
In asynchronous compiler need to know what operator should **call** after async is **completed**, that is two reason why `Task` class looks like:

```c#

class MyTask
{
    private bool _completed;
    private Exception? _error;
    private Action<MyTask>? _continuation;
    private ExecutionContext? _ec;
    ...
}

```

* `_continuation` refers to a piece of code that gets executed after the completion of an asynchronous operation. It allows you to specify what should happen once an asynchronous task finishes, whether it succeeds, fails, or is canceled.
* `_completed` indicate is it done or not
* `_error` - not null of fails

`Task` is a protocol for asynchronous operations.

If we add an **Iterator** to `Task` it will be a full picture. `Iterator` with `MoveNext()` show a current **state** of iteration with current values.

```c#
public static IEnumerable<int> Fib()
{
    int prev = 0, next = 1;
    yield return prev;
    yield return next;

    while (true)
    {
        int sum = prev + next;
        yield return sum;
        prev = next;
        next = sum;
    }

```

```c#
using IEnumerator<int> e = Fib().GetEnumerator();
while (e.MoveNext())
{
    int i = e.Current;
    if (i > 100) break;
    Console.Write($"{i} ");
}

```
[Go here for details](https://devblogs.microsoft.com/dotnet/how-async-await-really-works/)

[and translation](https://habr.com/ru/articles/732738/)

Example:
```c#
public async Task CopyStreamToStreamAsync(Stream source, Stream destination)
{
    var buffer = new byte[0x1000];
    int numRead;
    while ((numRead = await source.ReadAsync(buffer, 0, buffer.Length)) != 0)
    {
        await destination.WriteAsync(buffer, 0, numRead);
    }
}
```

Compiled version:

```c#
[AsyncStateMachine(typeof(<CopyStreamToStreamAsync>d__0))]
public Task CopyStreamToStreamAsync(Stream source, Stream destination)
{
    <CopyStreamToStreamAsync>d__0 stateMachine = default;
    stateMachine.<>t__builder = AsyncTaskMethodBuilder.Create();
    stateMachine.source = source;
    stateMachine.destination = destination;
    stateMachine.<>1__state = -1;
    stateMachine.<>t__builder.Start(ref stateMachine);
    return stateMachine.<>t__builder.Task;
}

private struct <CopyStreamToStreamAsync>d__0 : IAsyncStateMachine
{
    public int <>1__state;
    public AsyncTaskMethodBuilder <>t__builder;
    public Stream source;
    public Stream destination;
    private byte[] <buffer>5__2;
    private TaskAwaiter <>u__1;
    private TaskAwaiter<int> <>u__2;

    ...
}
```

The compiler has generated a struct named `<CopyStreamToStreamAsync>d__0`, and it’s zero-initialized an instance of that struct on the stack. Importantly, if the async method completes synchronously, this state machine will never have left the stack. That means there’s no allocation associated with the state machine unless the method needs to complete asynchronously, meaning it `awaits` something that’s not yet completed by that point. 

This struct is the state machine for the method, containing not only all of the transformed logic from what the developer wrote, but also fields for tracking the current position in that method as well as all of the “local” state the compiler lifted out of the method that needs to survive between `MoveNext` invocations. It’s the logical equivalent of the `IEnumerable<T>/IEnumerator<T>` implementation we saw in the iterator.

After initializing the state machine, we see a call to [`AsyncTaskMethodBuilder.Create()`](https://github.com/dotnet/runtime/blob/6319039691477bf9296a0d62fd4a2491868966d8/src/libraries/System.Private.CoreLib/src/System/Runtime/CompilerServices/AsyncTaskMethodBuilder.cs#L25).

In this context, such a “builder” is something that knows how to create an instance of that type (the `Task` property), complete it either successfully and with a result if appropriate (`SetResult`) or with an exception (`SetException`), and handle hooking up continuations to awaited things that haven’t yet completed (`AwaitOnCompleted/AwaitUnsafeOnCompleted`). In the case of `System.Threading.Tasks.Task`, it is by default associated with the `AsyncTaskMethodBuilder`. Normally that association is provided via an `[AsyncMethodBuilder(...)]` attribute applied to the type, but Task is known specially to C# and so isn’t actually adorned with that attribute. As such, the compiler has reached for the builder to use for this async method, and is constructing an instance of it using the `Create` method that’s part of the pattern. Note that as with the state machine, `AsyncTaskMethodBuilder` is also a struct, so there’s no allocation here, either.

The state machine is then populated with the arguments to this entry point method. Those parameters need to be available to the body of the method that’s been moved into `MoveNext`, and as such these arguments need to be stored in the state machine so that they can be referenced by the code on the subsequent call to MoveNext. The state machine is also initialized to be in the initial `-1` state. If `MoveNext` is called and the state is `-1`, we’ll end up starting logically at the beginning of the method.

Now the most unassuming but most consequential line: a call to the builder’s [`Start`](https://github.com/dotnet/runtime/blob/6319039691477bf9296a0d62fd4a2491868966d8/src/libraries/System.Private.CoreLib/src/System/Runtime/CompilerServices/AsyncTaskMethodBuilder.cs#L32-L33) method. This is another part of the pattern that must be exposed on a type used in the return position of an async method, and it’s used to perform the initial `MoveNext` on the state machine. The builder’s` Start` method is effectively just this:

```c#
public void Start<TStateMachine>(ref TStateMachine stateMachine) where TStateMachine : IAsyncStateMachine
{
    stateMachine.MoveNext();
}
```


## ThreadPool
**ThreadPool** (пул потоков) в C# — это коллекция потоков, управляемая .NET, которая позволяет эффективно управлять созданием и выполнением потоков для выполнения короткоживущих задач. Пул потоков снижает накладные расходы, связанные с частым созданием и уничтожением потоков, и позволяет эффективно распределять ресурсы процессора для многозадачных приложений.

### Зачем нужен ThreadPool

1. **Уменьшение накладных расходов на создание потоков**:
   - Создание и завершение потоков в C# — это ресурсоемкие операции. Пул потоков создает заранее определенное количество потоков (или в случае увеличения нагрузки, создает новые потоки динамически), которые переиспользуются для выполнения новых задач.
   
2. **Управление параллелизмом**:
   - Пул потоков автоматически управляет количеством одновременно работающих потоков, учитывая возможности процессора и текущую нагрузку на систему, чтобы избежать слишком большого количества потоков, что могло бы вызвать деградацию производительности.

3. **Оптимизация для коротких задач**:
   - Пул потоков особенно эффективен для выполнения множества коротких задач, которые завершаются за короткое время, например, операций ввода-вывода, обработки событий или вычислительных операций, которые не требуют долгого выполнения.

4. **Автоматическое управление приоритетами**:
   - Потоки в пуле имеют оптимальные настройки приоритетов и конфигураций, что упрощает управление потоками в многозадачном приложении.

5. **Обеспечение гибкости для параллельного выполнения**:
   - Пул потоков управляет задачами параллельно, что позволяет масштабировать приложение на нескольких ядрах процессора. Он динамически добавляет потоки, если текущие не успевают справиться с объемом работы, или уменьшает их количество, если нагрузка падает.

### Как работает ThreadPool

ThreadPool работает, как очередь задач: задачи поступают в очередь, и когда поток освобождается, он забирает следующую задачу на выполнение. .NET управляет числом потоков в пуле и регулирует его в зависимости от текущих задач и нагрузки.

### Использование ThreadPool

Для работы с пулом потоков в C# можно использовать статический класс `ThreadPool`, который предоставляет методы для выполнения задач в потоках пула. Один из основных методов — `ThreadPool.QueueUserWorkItem`, который добавляет задачу в очередь пула.

```csharp
using System;
using System.Threading;

class Program
{
    static void Main()
    {
        // Добавляем задачи в пул потоков
        ThreadPool.QueueUserWorkItem(ProcessData, "Task 1");
        ThreadPool.QueueUserWorkItem(ProcessData, "Task 2");

        Console.WriteLine("Tasks are queued.");
        Thread.Sleep(1000); // Задержка, чтобы задачи завершились
    }

    static void ProcessData(object state)
    {
        Console.WriteLine($"Processing {state} on thread {Thread.CurrentThread.ManagedThreadId}");
        Thread.Sleep(500); // Имитация работы
    }
}
```

В этом примере задачи `ProcessData` добавляются в пул потоков и выполняются потоками из пула.

### Преимущества и недостатки ThreadPool

#### Преимущества
- **Эффективное управление ресурсами** за счет повторного использования потоков.
- **Снижение накладных расходов** на создание и уничтожение потоков.
- **Автоматическое масштабирование** с учетом текущей нагрузки на систему.
- **Поддержка многопоточности** и параллельного выполнения задач.

#### Недостатки
- **Ограниченный контроль** над потоками (например, нельзя установить индивидуальный приоритет).
- **Подходит только для короткоживущих задач**. Долгоживущие задачи блокируют потоки пула, снижая производительность.
- **Неявная обработка исключений**. Исключения внутри задачи могут завершить выполнение потока и вызвать утечки, если не обработать их правильно.

### Заключение

**ThreadPool** полезен, когда требуется быстро выполнять множество короткоживущих задач параллельно. Он автоматически управляет потоками, снижает накладные расходы на создание потоков и поддерживает стабильную производительность системы, распределяя задачи равномерно и освобождая программиста от ручного управления потоками.


## AsyncLocal<T> vs ThreadLocal<T>

`AsyncLocal<T>` и `ThreadLocal<T>` в .NET используются для хранения данных, уникальных для определённого контекста выполнения. Хотя оба способа помогают сохранять данные в изолированных единицах, они работают по-разному.

### 1. **ThreadLocal<T>**

- **Назначение**: Хранит данные, привязанные к конкретному потоку. Если переменная объявлена как `ThreadLocal`, каждый поток, обращающийся к этой переменной, получает свой экземпляр данных.
- **Использование**: Полезен в многопоточном коде, когда нужно иметь отдельное состояние для каждого потока.
- **Пример**:

  ```csharp
  ThreadLocal<int> threadLocalValue = new ThreadLocal<int>(() => 0);

  // В каждом потоке будет своя копия данных
  threadLocalValue.Value = 42;
  ```

- **Особенность**: Поскольку `ThreadLocal` хранит данные на уровне потока, он не изменит свое значение при переключении на другой поток, что может привести к непредсказуемому поведению в асинхронных операциях, где выполнение может перемещаться между потоками (например, в `async/await` методах).

### 2. **AsyncLocal<T>**

- **Назначение**: Хранит данные, привязанные к асинхронному контексту выполнения. Данные `AsyncLocal` передаются при переходах в `await`, обеспечивая их доступность в пределах всей асинхронной цепочки вызовов.
- **Использование**: Полезен в асинхронном коде, где важно сохранить данные между вызовами `await`, независимо от того, выполняются ли они на одном потоке или на разных.
- **Пример**:

  ```csharp
  AsyncLocal<int> asyncLocalValue = new AsyncLocal<int>();

  asyncLocalValue.Value = 42; // Значение доступно в пределах асинхронного контекста
  ```

- **Особенность**: `AsyncLocal` сохраняет данные в пределах текущего асинхронного контекста. Это значит, что данные будут доступны при перемещении между потоками при использовании `async/await`, но не будут "видны" другим независимым асинхронным операциям.

### Сравнение

| Характеристика          | ThreadLocal<T>                                | AsyncLocal<T>                               |
|-------------------------|-----------------------------------------------|---------------------------------------------|
| **Контекст**            | Уровень потока                                | Уровень асинхронного контекста              |
| **Использование**       | Многопоточные приложения                      | Асинхронные операции с `async/await`        |
| **Сохранение данных**   | Сохраняет данные только для текущего потока   | Сохраняет данные для текущего асинхронного контекста |
| **Переключение потоков**| Данные не передаются                         | Данные передаются при переключении потоков  |
| **Подходит для**        | Многопоточность                               | Асинхронность (async/await)                 |

### Когда использовать

- **ThreadLocal** подходит для сценариев с многопоточностью, где нужно сохранить данные, уникальные для каждого потока.
- **AsyncLocal** используется в асинхронных сценариях, где данные должны сохраняться в асинхронной цепочке вызовов независимо от потоков.

Таким образом, если приложение сильно зависит от `async/await`, лучше применять `AsyncLocal`, чтобы избежать неожиданных результатов из-за смены потоков.

## async/await vs Thread
Асинхронность и многопоточность — это два разных подхода к выполнению задач параллельно или в определенной независимости от основного потока выполнения, но они имеют разные цели и внутренние механизмы работы.

### 1. **Основное различие**

- **Асинхронность** позволяет программе выполнять задачу без блокировки основного потока, позволяя ожидать окончания операции, не простаивая впустую. Обычно используется для ввода/вывода, работы с файлами, сетевыми запросами и другими операциями, которые не нагружают процессор.
- **Многопоточность** позволяет выполнять несколько задач одновременно, распределяя их на разные потоки, которые могут выполняться параллельно. Используется для задач, требующих активного участия процессора (вычислений), а не просто ожидания завершения операций.

### 2. **Пример: Различие в назначении**

- **Асинхронность**: В интерфейсе пользовательского приложения при выполнении запроса к базе данных мы можем продолжать взаимодействовать с интерфейсом, пока данные не загрузятся, потому что запрос выполняется асинхронно.
- **Многопоточность**: Например, если нужно обработать изображение, можно использовать несколько потоков, чтобы распределить разные части изображения по потокам, ускоряя обработку.

### 3. **Технические различия**

| Характеристика                    | Асинхронность (async/await)                                                               | Многопоточность (Thread)                                                   |
|-----------------------------------|------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| **Использование процессора**      | Не нагружает процессор: простаивает в ожидании ответа                                    | Активно использует процессор, выполняя операции параллельно               |
| **Основная цель**                 | Устранение блокировок, освобождение основного потока для других задач                     | Распределение задач, требующих вычислений, между потоками                  |
| **Механизм реализации**           | Управляется через события и обратные вызовы                                              | Управляется потоками или пулом потоков                                     |
| **Тип задач**                     | Подходит для задач с I/O (ввод/вывод), которые часто "ждут" ответа (например, HTTP-запрос) | Подходит для задач с высокой нагрузкой на CPU (например, математические расчеты) |
| **Блокировка**                    | Не блокирует поток: другие задачи могут выполняться в это время                           | Могут блокироваться, если требуется синхронизация доступа к общим данным   |
| **Пример API**                    | `async/await`, `Task`                                                                    | `Thread`, `Task`, `Parallel.For`                                           |

### 4. **Асинхронность (async/await)**

Асинхронность позволяет коду не блокировать основной поток, когда требуется подождать завершения задачи. Она основана на использовании конструкций `async` и `await`, что позволяет выполнять длительные операции, такие как сетевые запросы или операции с файлами, не блокируя основной поток.

Пример:

```csharp
public async Task<string> GetDataFromApiAsync()
{
    // Асинхронный запрос не блокирует текущий поток
    HttpClient client = new HttpClient();
    string response = await client.GetStringAsync("https://api.example.com/data");
    return response;
}
```

**Что происходит:** Когда программа доходит до `await`, она "освобождает" текущий поток и продолжает выполнение других задач, пока не завершится `GetStringAsync`.

### 5. **Многопоточность (Thread)**

Многопоточность позволяет параллельно выполнять несколько задач, используя разные потоки. Это эффективно для операций, активно использующих процессор, поскольку каждый поток может выполнять часть работы параллельно с другими потоками.

Пример:

```csharp
public void ProcessData()
{
    Thread thread = new Thread(() =>
    {
        // Этот код выполняется в отдельном потоке
        Console.WriteLine("Processing data in a new thread.");
    });
    thread.Start();
}
```

**Что происходит:** Создается новый поток, и код в лямбда-выражении выполняется параллельно с основным потоком.

### 6. **Асинхронность с `Task` и многопоточность с `Thread`: что выбрать?**

- **Асинхронность с `Task`** лучше использовать для ввода-вывода и ожидания сетевых запросов или файловых операций. Она освобождает поток для других задач и снижает блокировки.
- **Многопоточность с `Thread`** лучше подходит для длительных вычислений, когда задачи могут выполняться параллельно и требуют большого количества операций процессора.

### 7. **Асинхронные потоки (Асинхронность + Многопоточность)**

Асинхронные операции в C# могут работать в комбинации с многопоточностью. Например, можно использовать `async/await` для обработки асинхронных операций ввода-вывода и запускать их в фоновом потоке:

```csharp
public async Task RunTaskInBackgroundAsync()
{
    await Task.Run(() =>
    {
        // Этот код выполняется асинхронно в фоновом потоке
        Console.WriteLine("Task running in background.");
    });
}
```

### 8. **Итоговое сравнение и использование**

- **Асинхронность** подходит для операций ожидания и I/O: веб-запросы, операции с файлами и базами данных. Она экономит ресурсы, позволяя продолжать выполнять другие задачи.
- **Многопоточность** хороша для сложных вычислительных задач и позволяет параллельно выполнять код на нескольких потоках.

В целом, **асинхронность** более удобна для большинства задач в современных приложениях, так как повышает отзывчивость, тогда как **многопоточность** дает более полный контроль для распределения нагрузок, особенно при высоких вычислительных задачах.

## `Semaphore` and `SemaphoreSlim`

`Semaphore` и `SemaphoreSlim` — это два класса синхронизации в C# для управления доступом к ограниченному числу ресурсов. Оба работают по принципу счётчика, который ограничивает количество потоков, одновременно выполняющих код, но имеют несколько различий в плане эффективности и использования.

### 1. **Общие концепции**

- **Semaphore** позволяет ограничить количество потоков, которые одновременно могут выполнять определённый участок кода. Например, можно создать семафор, который допускает только 3 потока.
- **SemaphoreSlim** — это более лёгкая версия `Semaphore`, разработанная специально для асинхронного и однопроцессного использования. Она предоставляет улучшенную производительность и упрощенную реализацию для ситуаций, где требуется асинхронная работа.

### 2. **Сравнение `Semaphore` и `SemaphoreSlim`**

| Характеристика                   | `Semaphore`                                                                                   | `SemaphoreSlim`                                                                                         |
|----------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| **Цель**                         | Позволяет синхронизировать доступ к ресурсу между несколькими процессами и потоками           | Оптимизирован для многопоточного управления внутри одного процесса                                      |
| **Поддержка межпроцессной работы** | Поддерживает межпроцессную синхронизацию (может использоваться между процессами)             | Работает только в пределах одного процесса                                                              |
| **Производительность**           | Более тяжелый, медленный, так как взаимодействует с ОС                                        | Легковеснее и быстрее, оптимизирован для C# приложений                                                   |
| **Асинхронная поддержка**        | Поддержка асинхронности ограничена                                                           | Полная поддержка асинхронности через `WaitAsync` и `Release`, что упрощает работу с `async/await`       |
| **Реализация сброса (Release)**  | Требует более длительного времени для сброса и более сложен в управлении                      | Проще и быстрее освобождает ресурсы, специально разработан для более простого управления ресурсами      |
| **Использование**                | `Semaphore` создается с именем и может быть разделён между процессами                         | `SemaphoreSlim` создается внутри процесса и чаще используется для синхронизации потоков в асинхронном коде |

### 3. **Примеры использования**

#### Пример использования `Semaphore`

`Semaphore` полезен, когда нужно управлять доступом к ресурсу между несколькими процессами или потоками:

```csharp
Semaphore semaphore = new Semaphore(2, 2); // Допускает 2 потока одновременно

void AccessResource()
{
    semaphore.WaitOne(); // Вход в критическую секцию
    try
    {
        Console.WriteLine("Thread {0} is accessing the resource", Thread.CurrentThread.ManagedThreadId);
        Thread.Sleep(2000); // Симулируем работу
    }
    finally
    {
        semaphore.Release(); // Освобождаем семафор
    }
}
```

#### Пример использования `SemaphoreSlim`

`SemaphoreSlim` используется для синхронизации потоков в одном процессе и позволяет легко работать с асинхронным кодом:

```csharp
SemaphoreSlim semaphoreSlim = new SemaphoreSlim(2, 2); // Допускает 2 потока одновременно

async Task AccessResourceAsync()
{
    await semaphoreSlim.WaitAsync(); // Асинхронный вход в критическую секцию
    try
    {
        Console.WriteLine("Thread {0} is accessing the resource asynchronously", Thread.CurrentThread.ManagedThreadId);
        await Task.Delay(2000); // Симулируем асинхронную работу
    }
    finally
    {
        semaphoreSlim.Release(); // Освобождаем семафор
    }
}
```

### 4. **Когда использовать**

- **`Semaphore`**: Используется, когда требуется межпроцессная синхронизация (например, доступ к файлам или устройствам, к которым одновременно могут обращаться несколько процессов).
- **`SemaphoreSlim`**: Рекомендуется для синхронизации потоков в одном процессе, особенно для асинхронного программирования, так как он оптимизирован для `async/await` и быстрее освобождает ресурсы.

### 5. **Заключение**

В современных приложениях предпочтительнее использовать `SemaphoreSlim`, если не требуется межпроцессная синхронизация. Он более производителен и легковесен для однопроцессной работы и отлично подходит для асинхронного программирования. `Semaphore` стоит использовать только в редких случаях, когда важно ограничение доступа к ресурсу между несколькими процессами.