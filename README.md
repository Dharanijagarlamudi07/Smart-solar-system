// Relay pins
int essentialRelay = 8;
int nonEssentialRelay = 9;

// LED pins
int greenLED = 4;
int yellowLED = 5;
int redLED = 6;

float batteryVoltage = -1;

float highLevel = 4.0;
float mediumLevel = 3.6;

void setup() {
  Serial.begin(9600);

  pinMode(essentialRelay, OUTPUT);
  pinMode(nonEssentialRelay, OUTPUT);

  pinMode(greenLED, OUTPUT);
  pinMode(yellowLED, OUTPUT);
  pinMode(redLED, OUTPUT);

  Serial.println("Enter Battery Voltage:");
}

void loop() {

  if (Serial.available()) {

    String input = Serial.readStringUntil('\n');
    input.trim(); 
    // remove spaces

    if (input.length() > 0) {
      batteryVoltage = input.toFloat();

      Serial.print("Voltage Set To: ");
      Serial.println(batteryVoltage);
    }
  }

  if (batteryVoltage < 0) return;

  // HIGH
  if (batteryVoltage >= highLevel) {

    digitalWrite(greenLED, HIGH);
    digitalWrite(yellowLED, LOW);
    digitalWrite(redLED, LOW);

    digitalWrite(essentialRelay, LOW);
    digitalWrite(nonEssentialRelay, LOW);

    Serial.println("STATUS: HIGH");
  }

  // MEDIUM
  else if (batteryVoltage >= mediumLevel) {

    digitalWrite(greenLED, LOW);
    digitalWrite(yellowLED, HIGH);
    digitalWrite(redLED, LOW);

    digitalWrite(essentialRelay, LOW);
    digitalWrite(nonEssentialRelay, LOW);

    Serial.println("STATUS: MEDIUM");
  }

  // LOW
  else {

    digitalWrite(greenLED, LOW);
    digitalWrite(yellowLED, LOW);
    digitalWrite(redLED, HIGH);

    digitalWrite(essentialRelay, LOW);      // essential ON
    digitalWrite(nonEssentialRelay, HIGH);  // non-essential OFF

    Serial.println("STATUS: LOW");
  }

  delay(1000);
}# Smart-solar-system
