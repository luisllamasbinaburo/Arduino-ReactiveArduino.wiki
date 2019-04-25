# Aggregates Examples
## Count/Sum/Min/Max/Average/RMS
```c++
#include "ReactiveArduinoLib.h"

auto observableInt = Reactive::FromProperty<int>();

void setup()
{
	Serial.begin(9600);
	while (!Serial) delay(1);

	observableInt
		>> Reactive::Max<int>()  //same for Sum, Min, Max, Average or RMS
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