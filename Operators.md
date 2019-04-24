//
First()

//
Last()

//
Distinct() 

//
Where(ReactiveCondition<T> condition)

//
Select(ReactiveFunction<T> function)

//
If(ReactiveCondition<T> condition, ReactiveAction<T> function)

//
ForEach(ReactiveAction<T> function)

//
Map(ReactiveMap<Torig, Tdest> map)

//
Toggle(bool state = false)

//
Cast()

//
Skip(size_t num)

//
SkipUntil(ReactiveCondition<T> condition)

//
SkipWhile(ReactiveCondition<T> condition)

//
Take(size_t num)

//
TakeAt(size_t index)

//
TakeFirst()

//
TakeLast()

//
TakeUntil(ReactiveCondition<T> condition)

//
TakeWhile(ReactiveCondition<T> condition)

//
Millis()

//
Micros()

//
ElapsedMillis()

//
ElapsedMicros()

//
NotReset()

//
Loop()

//
Repeat(size_t N)

//
Split(char separator = ',')

//
Buffer()

//
Join(char separator = ',')

//
ParseInt()

//
ParseFloat()