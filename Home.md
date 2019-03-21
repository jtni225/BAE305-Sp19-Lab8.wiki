# Lab 8 - Transistors and Transistor Switches 
# By: Amelia Bolin, James Nichols and Thomas Ruggles
# Summary
# Materials

# Assembly Procedures

# Test Equipment

# Test Procedures
```
void setup() {
  pinMode (11, OUTPUT);
}

int i;
int s;
void loop() {
  for (i = 0; i <= 30; i = i + 1)
    {s = (255/5)/6 * i;
    analogWrite(11, s);
    delay(1000);
    }
  delay(10000);
  for (i = 0; i <= 30; i = i + 1)
    {s = 255 - (255/5)/6 * i;
    analogWrite(11, s);
    delay(1000);
    }
  delay(10000);
}
```
# Test Results

# Discussion