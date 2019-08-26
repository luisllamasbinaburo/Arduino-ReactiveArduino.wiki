## Count/Sum/Min/Max/Average/RMS
```c++
#include "ReactiveArduinoLib.h"

void setup()
{
	Serial.begin(115200);
	while (!Serial) delay(1);

	Reactive::FromRange(10, 20, 2)
	.Max()  //same for Sum, Min, Max, Average or RMS
	.ToSerial();
}

void loop()
{
}
```