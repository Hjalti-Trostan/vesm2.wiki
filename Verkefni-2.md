**### Kóði:**

**#liður 1**

const int ledPin = 13;

const int ldrPin = A0;

void setup() {

Serial.begin(9600);

pinMode(ledPin, OUTPUT);

pinMode(ldrPin, INPUT);

}

void loop() {

int ldrStatus = analogRead(ldrPin);

if (ldrStatus <= 600) {

digitalWrite(ledPin, HIGH);

Serial.print("Its DARK, Turn on the LED : ");

Serial.println(ldrStatus);

} else {

digitalWrite(ledPin, LOW);

Serial.print("Its BRIGHT, Turn off the LED : ");

Serial.println(ldrStatus);

}

}

**### Spurningar**

**#liður 1**

Duty Cycle er sú prósenta sem rafmerki er í gangi. Td ef þú ert með 1 sek púls og þú ert með 50% duty cycle er rafmerkið á í .5 sek og af í .5 sek og ef duty cyle er 70% er rafmagnið á í .7 sek... so on and so forth

**#liður 2**

#hluti 1

Sensorinn er frekar nákvæmur með aðeins 3mm, plús eða mínus 