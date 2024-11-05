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

### AsyncLocal vs ThreadLocal
<html>
<body>
<!--StartFragment--><p><code>AsyncLocal&lt;T&gt;</code> и <code>ThreadLocal&lt;T&gt;</code> в .NET используются для хранения данных, уникальных для определённого контекста выполнения. Хотя оба способа помогают сохранять данные в изолированных единицах, они работают по-разному.</p><h3>1. <strong>ThreadLocal&lt;T&gt;</strong></h3><ul><li><p><strong>Назначение</strong>: Хранит данные, привязанные к конкретному потоку. Если переменная объявлена как <code>ThreadLocal</code>, каждый поток, обращающийся к этой переменной, получает свой экземпляр данных.</p></li><li><p><strong>Использование</strong>: Полезен в многопоточном коде, когда нужно иметь отдельное состояние для каждого потока.</p></li><li><p><strong>Пример</strong>:</p><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary">csharp</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Копировать код</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-csharp">ThreadLocal&lt;<span class="hljs-built_in">int</span>&gt; threadLocalValue = <span class="hljs-keyword">new</span> ThreadLocal&lt;<span class="hljs-built_in">int</span>&gt;(() =&gt; <span class="hljs-number">0</span>);

<span class="hljs-comment">// В каждом потоке будет своя копия данных</span>
threadLocalValue.Value = <span class="hljs-number">42</span>;
</code></div></div></pre></li><li><p><strong>Особенность</strong>: Поскольку <code>ThreadLocal</code> хранит данные на уровне потока, он не изменит свое значение при переключении на другой поток, что может привести к непредсказуемому поведению в асинхронных операциях, где выполнение может перемещаться между потоками (например, в <code>async/await</code> методах).</p></li></ul><h3>2. <strong>AsyncLocal&lt;T&gt;</strong></h3><ul><li><p><strong>Назначение</strong>: Хранит данные, привязанные к асинхронному контексту выполнения. Данные <code>AsyncLocal</code> передаются при переходах в <code>await</code>, обеспечивая их доступность в пределах всей асинхронной цепочки вызовов.</p></li><li><p><strong>Использование</strong>: Полезен в асинхронном коде, где важно сохранить данные между вызовами <code>await</code>, независимо от того, выполняются ли они на одном потоке или на разных.</p></li><li><p><strong>Пример</strong>:</p><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary">csharp</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Копировать код</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-csharp">AsyncLocal&lt;<span class="hljs-built_in">int</span>&gt; asyncLocalValue = <span class="hljs-keyword">new</span> AsyncLocal&lt;<span class="hljs-built_in">int</span>&gt;();

asyncLocalValue.Value = <span class="hljs-number">42</span>; <span class="hljs-comment">// Значение доступно в пределах асинхронного контекста</span>
</code></div></div></pre></li><li><p><strong>Особенность</strong>: <code>AsyncLocal</code> сохраняет данные в пределах текущего асинхронного контекста. Это значит, что данные будут доступны при перемещении между потоками при использовании <code>async/await</code>, но не будут "видны" другим независимым асинхронным операциям.</p></li></ul><h3>Сравнение</h3>
Характеристика | ThreadLocal<T> | AsyncLocal<T>
-- | -- | --
Контекст | Уровень потока | Уровень асинхронного контекста
Использование | Многопоточные приложения | Асинхронные операции с async/await
Сохранение данных | Сохраняет данные только для текущего потока | Сохраняет данные для текущего асинхронного контекста
Переключение потоков | Данные не передаются | Данные передаются при переключении потоков
Подходит для | Многопоточность | Асинхронность (async/await)

<h3>Когда использовать</h3><ul><li><strong>ThreadLocal</strong> подходит для сценариев с многопоточностью, где нужно сохранить данные, уникальные для каждого потока.</li><li><strong>AsyncLocal</strong> используется в асинхронных сценариях, где данные должны сохраняться в асинхронной цепочке вызовов независимо от потоков.</li></ul><p>Таким образом, если приложение сильно зависит от <code>async/await</code>, лучше применять <code>AsyncLocal</code>, чтобы избежать неожиданных результатов из-за смены потоков.</p><!--EndFragment-->
</body>
</html>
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

### AsyncLocal<T> vs ThreadLocal<T>

<html>
<body>
<p><code>AsyncLocal&lt;T&gt;</code> и <code>ThreadLocal&lt;T&gt;</code> в .NET используются для хранения данных, уникальных для определённого контекста выполнения. Хотя оба способа помогают сохранять данные в изолированных единицах, они работают по-разному.</p>
<h3>1. <strong>ThreadLocal&lt;T&gt;</strong></h3>
<ul>
<li>
<p>
<strong>Назначение</strong>: Хранит данные, привязанные к конкретному потоку. Если переменная объявлена как <code>ThreadLocal</code>, каждый поток, обращающийся к этой переменной, получает свой экземпляр данных.</p></li><li><p><strong>Использование</strong>: Полезен в многопоточном коде, когда нужно иметь отдельное состояние для каждого потока.
</p>
</li>
<li><strong>Пример</strong>:</li>

```c#
ThreadLocal<int> threadLocalValue = new ThreadLocal<int>(() => 0);

// В каждом потоке будет своя копия данных
threadLocalValue.Value = 42;
```

<li><p><strong>Особенность</strong>: Поскольку <code>ThreadLocal</code> хранит данные на уровне потока, он не изменит свое значение при переключении на другой поток, что может привести к непредсказуемому поведению в асинхронных операциях, где выполнение может перемещаться между потоками (например, в <code>async/await</code> методах).
</p></li>
</ul>

<h3>2. <strong>AsyncLocal&lt;T&gt;</strong></h3>
<ul>
<li><p><strong>Назначение</strong>: Хранит данные, привязанные к асинхронному контексту выполнения. Данные <code>AsyncLocal</code> передаются при переходах в <code>await</code>, обеспечивая их доступность в пределах всей асинхронной цепочки вызовов.</p></li>
<li><p><strong>Использование</strong>: Полезен в асинхронном коде, где важно сохранить данные между вызовами <code>await</code>, независимо от того, выполняются ли они на одном потоке или на разных.</p></li>
<li><p><strong>Пример</strong>:</p></li>

```c#
AsyncLocal<int> asyncLocalValue = new AsyncLocal<int>();

asyncLocalValue.Value = 42; // Значение доступно в пределах асинхронного контекста
```


<li><p><strong>Особенность</strong>: <code>AsyncLocal</code> сохраняет данные в пределах текущего асинхронного контекста. Это значит, что данные будут доступны при перемещении между потоками при использовании <code>async/await</code>, но не будут "видны" другим независимым асинхронным операциям.</p></li>
</ul>

<h3>Сравнение</h3>
Характеристика | ThreadLocal<T> | AsyncLocal<T>
-- | -- | --
Контекст | Уровень потока | Уровень асинхронного контекста
Использование | Многопоточные приложения | Асинхронные операции с async/await
Сохранение данных | Сохраняет данные только для текущего потока | Сохраняет данные для текущего асинхронного контекста
Переключение потоков | Данные не передаются | Данные передаются при переключении потоков
Подходит для | Многопоточность | Асинхронность (async/await)

<h3>Когда использовать</h3>
<ul><li><strong>ThreadLocal</strong> подходит для сценариев с многопоточностью, где нужно сохранить данные, уникальные для каждого потока.</li><li><strong>AsyncLocal</strong> используется в асинхронных сценариях, где данные должны сохраняться в асинхронной цепочке вызовов независимо от потоков.</li></ul>
<p>Таким образом, если приложение сильно зависит от <code>async/await</code>, лучше применять <code>AsyncLocal</code>, чтобы избежать неожиданных результатов из-за смены потоков.</p>
</body>
</html>