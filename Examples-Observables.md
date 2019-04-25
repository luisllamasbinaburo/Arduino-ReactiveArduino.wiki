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
