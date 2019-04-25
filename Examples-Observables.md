*★ = important*

## FromProperty ★
```c++
#include "ReactiveArduinoLib.h"

auto observableInt = Reactive::FromProperty<int>();

void setup()
{
	Serial.begin(9600);
	while (!Serial) delay(1);

	observableInt
	>> Reactive::ToSerial<int>();
}

void loop()
{
	delay(1000);
	observableInt = 1;
	delay(1000);
	observableInt = 2;
	delay(1000);
	observableInt = 2;
	delay(1000);
	observableInt = 3;
}
```

## Range
```c++
#include "ReactiveArduinoLib.h"

void setup()
{
	Serial.begin(9600);
	while (!Serial) delay(1);

	Reactive::FromRange<int>(1, 10, 2)
	>> Reactive::ToSerial<int>();
}

void loop()
{
}
```

## RangeDefer
```c++
#include "ReactiveArduinoLib.h"

auto observableRange = Reactive::FromRangeDefer<int>(1, 5, 1);

void setup()
{
	Serial.begin(9600);
	while (!Serial) delay(1);

	observableRange
	>> Reactive::ToSerial<int>();
}

void loop()
{
	observableRange.Next();
	delay(1000);
}
```

## Array
```c++
#include "ReactiveArduinoLib.h"

int values[] = { 0, 1, 1, 2, 1, 5, 4 };
size_t valuesLength = sizeof(values) / sizeof(values[0]);

void setup()
{
	Serial.begin(9600);
	while (!Serial) delay(1);

	Reactive::FromArray(values, valuesLength)
	>> Reactive::ToSerial<int>();
}

void loop()
{
}
```

## ArrayDefer
```c++
#include "ReactiveArduinoLib.h"

int values[] = { 0, 1, 1, 2, 1, 5, 4 };
size_t valuesLength = sizeof(values) / sizeof(values[0]);

auto observableArray = Reactive::FromArrayDefer<int>(values, valuesLength);

void setup()
{
	Serial.begin(9600);
	while (!Serial) delay(1);

	observableArray
	>> Reactive::ToSerial<int>();
}

void loop()
{
	observableArray.Next();
	delay(1000);
}
```

## Interval (millis or micros)
```c++
#include "ReactiveArduinoLib.h"

auto interval= Reactive::IntervalMillis<unsigned long>(1000);

void setup()
{
	interval
	>> Reactive::ToSerial<unsigned long>();
}

void loop()
{
	interval.Update();
}
```

## Timer (millis or micros)
```c++
#include "ReactiveArduinoLib.h"

auto timer = Reactive::TimerMillis<unsigned long>(1000);

void setup()
{
	timer
	>> Reactive::ToSerial<unsigned long>();
}

void loop()
{
	timer.Update();
}
```
## Digital Input
```c++
#include "ReactiveArduinoLib.h"

auto reactiveInput = Reactive::FromDigitalInput<int>(10, INPUT_PULLUP);

void setup()
{
	reactiveInput
	>> Reactive::ToSerial<int>();
}

void loop()
{
	reactiveInput.Next();
}
```

## Analog Input
```c++
#include "ReactiveArduinoLib.h"

auto reactiveInput = Reactive::FromAnalogInput<int>(A0, INPUT_PULLUP);

void setup()
{
	reactiveInput
	>> Reactive::ToSerial<int>();
}

void loop()
{
	reactiveInput.Next();
}
```

## FromSerial
#### Integer
```c++
#include "ReactiveArduinoLib.h"

auto observableSerial = Reactive::FromSerialInteger();

void setup()
{
	Serial.begin(9600);
	while (!Serial) delay(1);

	observableSerial
	>> Reactive::ToSerial<int>();
}

void loop()
{
	observableSerial.Recieve();
}
```

#### Float
```c++
#include "ReactiveArduinoLib.h"

auto observableSerial = Reactive::FromSerialFloat();

void setup()
{
	Serial.begin(9600);
	while (!Serial) delay(1);

	observableSerial
	>> Reactive::ToSerial<float>();
}

void loop()
{
	observableSerial.Recieve();
}
```

#### String
```c++
#include "ReactiveArduinoLib.h"

auto observableSerial = Reactive::FromSerialString();

void setup()
{
	Serial.begin(9600);
	while (!Serial) delay(1);

	observableSerial
	>> Reactive::ToSerial<String>();
}

void loop()
{
	observableSerial.Recieve();
}
```

#### Char
```c++
#include "ReactiveArduinoLib.h"

auto observableSerial = Reactive::FromSerialChar();

void setup()
{
	Serial.begin(9600);
	while (!Serial) delay(1);

	observableSerial
	>> Reactive::ToSerial<char>();
}

void loop()
{
	observableSerial.Recieve();
}
```