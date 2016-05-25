
const int buttonPin = 0;//pushbutton pin
const int buttonPin1 = 1;//  pushbutton pin
const int ledPin = 2;      //  LED pin
const int ledPin1 = 3;
int ledPinState = HIGH;         // the current state of the output pin
int ledPin1State = HIGH;
int buttonPinState;             // the current reading from the input pin
int buttonPin1State;
int lastButtonPinState = LOW;   // the previous reading from the input pin
int lastButtonPin1State = LOW;
long lastDebounceTime = 0;  // the last time the output pin was toggled
long debounceDelay = 50;    // the debounce time; increase if the output flickers

void setup() {
  pinMode(buttonPin,  INPUT);
  pinMode(buttonPin1, INPUT);
  pinMode(ledPin,    OUTPUT);
  pinMode(ledPin1,   OUTPUT);

  // set initial LED state
  digitalWrite(ledPin,   ledPinState);
  digitalWrite(ledPin1, ledPin1State);
}

void loop() {
  {  
    int reading = digitalRead(buttonPin);
    if (reading != lastButtonPinState) {
      lastDebounceTime = millis();
    } 

    if ((millis() - lastDebounceTime) > debounceDelay && reading != buttonPinState ) {
      {
        buttonPinState = reading;
        if (buttonPinState == HIGH) {
          ledPinState = !ledPinState;
        }
      } 
    }
    lastButtonPinState = reading;
  
  
    int reading =digitalRead(buttonPin1);
    if(reading!=lastButtonPin1State){
      lastDebounceTime=millis();
    }

    if ((millis() - lastDebounceTime) > debounceDelay && reading != buttonPin1State ) {
      {
        buttonPin1State=reading;
        if(buttonPin1State==HIGH){
          ledPinState = !ledPin1State;
        }
      }
    }
    lastButtonPin1State=reading;
  }

  // set the LED:
  digitalWrite(ledPin, ledPinState);
  digitalWrite(ledPin1, ledPin1State);

}