#SIMPLEST HCSR-04 ROVER 

```
*/
BD139 trankut moottoreille
*/

#define echoPin 7 // Echo Pin
#define trigPin 8 // Trigger Pin


//int maximumRange = 200; // Maximum range needed
//int minimumRange = 0; // Minimum range needed
long duration, distance; // Duration used to calculate distance

void setup() {
 Serial.begin (9600);
 pinMode(trigPin, OUTPUT);
 pinMode(echoPin, INPUT);

  pinMode(13, OUTPUT); //motors
  pinMode(12, OUTPUT); //motors
}

void loop() {
/* The following trigPin/echoPin cycle is used to determine the
 distance of the nearest object by bouncing soundwaves off of it. */ 
 digitalWrite(trigPin, LOW); 
 delayMicroseconds(2); 

 digitalWrite(trigPin, HIGH);
 delayMicroseconds(10); 
 
 digitalWrite(trigPin, LOW);
 duration = pulseIn(echoPin, HIGH);
 
 //Calculate the distance (in cm) based on the speed of sound.
 distance = duration/58.2;
 
 if (distance <= 10 ){
 /* Send a negative number to computer and Turn LED ON 
 to indicate "out of range" */
 Serial.println("rotate");
 rotate();


 }
 
 
 else {
 /* Send the distance to the computer using Serial protocol, and
 turn LED OFF to indicate successful reading. */
 Serial.println("forward");
 forward();
 }

 delay(100);
}




void forward()
{
  digitalWrite(12, HIGH);
  digitalWrite(13, HIGH);
 

}


void rotate()
{
  digitalWrite(12, HIGH);
  digitalWrite(13, LOW);

}
```


#KIRJASTO KOODINLUKUTAITO 
```
void setup() {

  pinMode(13, OUTPUT);
  pinMode(12, OUTPUT);
  pinMode(11, OUTPUT);
  pinMode(10, OUTPUT);
  pinMode(9, OUTPUT);
  pinMode(8, OUTPUT);
  pinMode(7, OUTPUT);
  pinMode(6, OUTPUT); //piste
}


void loop() {

digitalWrite(13, LOW);   //keskiviiva
digitalWrite(12, LOW);   //vasen yläreuna
digitalWrite(11, LOW);   //yläreuna
digitalWrite(10, LOW);   //oikea yläreuna
digitalWrite(9, LOW);   //piste
digitalWrite(8, LOW);   //oikea alareuna
digitalWrite(7, LOW);   //alareuna
digitalWrite(6, LOW);   //vasen alareuna
delay(100);

A();
  delay(1000);

B();
delay(1000);

C();
delay(1000);

TYHJA();
delay(100);

O();
delay(1000);

H();
delay(1000);

J();
delay(1000);

E();
delay(1000);

L();
delay(1000);

M();
delay(1000);

O();
delay(1000);

I();
delay(1000);

N();
delay(1000);

TYHJA();
delay(300);

N();
delay(1000);

I();
delay(1000);

N();
delay(1000);

L();
delay(1000);

U();
delay(1000);

K();
delay(1000);

U();
delay(1000);

T();
delay(1000);

A();
delay(1000);

I();
delay(1000);

T();
delay(1000);

O();
delay(1000);

TYHJA();
delay(1000);

K();
delay(1000);

I();
delay(1000);

R();
delay(1000);

J();
delay(1000);

A();
delay(1000);

S();
delay(1000);

T();
delay(1000);

O();
delay(1000);

S();
delay(1000);

TYHJA();
delay(300);

S();
delay(1000);

A();
delay(1000);

PISTE();
delay(500);

TYHJA();
delay(500);

PISTE();
delay(500);

TYHJA();
delay(500);

PISTE();
delay(500);

TYHJA();
delay(500);

}





void TYHJA()
{
  digitalWrite(13, HIGH);
  digitalWrite(12, HIGH);
  digitalWrite(11, HIGH);
  digitalWrite(10, HIGH);
  digitalWrite(9, HIGH);
  digitalWrite(8, HIGH);
  digitalWrite(7, HIGH);
  digitalWrite(6, HIGH);
}

void A()
{
  digitalWrite(13, LOW);
  digitalWrite(12, LOW);
  digitalWrite(11, LOW);
  digitalWrite(10, LOW);
  digitalWrite(9, HIGH);
  digitalWrite(8, LOW);
  digitalWrite(7, HIGH);
  digitalWrite(6, LOW);
}

void B()
{
digitalWrite(13, LOW);   //keskiviiva
digitalWrite(12, LOW);   //vasen yläreuna
digitalWrite(11, HIGH);   //yläreuna
digitalWrite(10, HIGH);   //oikea yläreuna
digitalWrite(9, HIGH);   //piste
digitalWrite(8, LOW);   //oikea alareuna
digitalWrite(7, LOW);   //alareuna
digitalWrite(6, LOW);   //vasen alareuna
}

void C()
{
digitalWrite(13, HIGH);   //keskiviiva
digitalWrite(12, LOW);   //vasen yläreuna
digitalWrite(11, LOW);   //yläreuna
digitalWrite(10, HIGH);   //oikea yläreuna
digitalWrite(9, HIGH);   //piste
digitalWrite(8, HIGH);   //oikea alareuna
digitalWrite(7, LOW);   //alareuna
digitalWrite(6, LOW);   //vasen alareuna
}

void D()
{
digitalWrite(13, LOW);   //keskiviiva
digitalWrite(12, HIGH);   //vasen yläreuna
digitalWrite(11, HIGH);   //yläreuna
digitalWrite(10, LOW);   //oikea yläreuna
digitalWrite(9, HIGH);   //piste
digitalWrite(8, LOW);   //oikea alareuna
digitalWrite(7, LOW);   //alareuna
digitalWrite(6, LOW);   //vasen alareuna
}


void O()
{
digitalWrite(13, HIGH);   //keskiviiva
digitalWrite(12, LOW);   //vasen yläreuna
digitalWrite(11, LOW);   //yläreuna
digitalWrite(10, LOW);   //oikea yläreuna
digitalWrite(9, HIGH);   //piste
digitalWrite(8, LOW);   //oikea alareuna
digitalWrite(7, LOW);   //alareuna
digitalWrite(6, LOW);   //vasen alareuna
}



void H()
{
digitalWrite(13, LOW);   //keskiviiva
digitalWrite(12, LOW);   //vasen yläreuna
digitalWrite(11, HIGH);   //yläreuna
digitalWrite(10, HIGH);   //oikea yläreuna
digitalWrite(9, HIGH);   //piste
digitalWrite(8, LOW);   //oikea alareuna
digitalWrite(7, HIGH);   //alareuna
digitalWrite(6, LOW);   //vasen alareuna
}


void J()
{
digitalWrite(13, HIGH);   //keskiviiva
digitalWrite(12, HIGH);   //vasen yläreuna
digitalWrite(11, HIGH);   //yläreuna
digitalWrite(10, LOW);   //oikea yläreuna
digitalWrite(9, HIGH);   //piste
digitalWrite(8, LOW);   //oikea alareuna
digitalWrite(7, LOW);   //alareuna
digitalWrite(6, HIGH);   //vasen alareuna
}


void E()
{
digitalWrite(13, LOW);   //keskiviiva
digitalWrite(12, LOW);   //vasen yläreuna
digitalWrite(11, LOW);   //yläreuna
digitalWrite(10, HIGH);   //oikea yläreuna
digitalWrite(9, HIGH);   //piste
digitalWrite(8, HIGH);   //oikea alareuna
digitalWrite(7, LOW);   //alareuna
digitalWrite(6, LOW);   //vasen alareuna
}


void M()
{
digitalWrite(13, HIGH);   //keskiviiva
digitalWrite(12, LOW);   //vasen yläreuna
digitalWrite(11, LOW);   //yläreuna
digitalWrite(10, LOW);   //oikea yläreuna
digitalWrite(9, HIGH);   //piste
digitalWrite(8, LOW);   //oikea alareuna
digitalWrite(7, HIGH);   //alareuna
digitalWrite(6, LOW);   //vasen alareuna
}


void N()
{
digitalWrite(13, LOW);   //keskiviiva
digitalWrite(12, HIGH);   //vasen yläreuna
digitalWrite(11, HIGH);   //yläreuna
digitalWrite(10, HIGH);   //oikea yläreuna
digitalWrite(9, HIGH);   //piste
digitalWrite(8, LOW);   //oikea alareuna
digitalWrite(7, HIGH);   //alareuna
digitalWrite(6, LOW);   //vasen alareuna
}


void I()
{
digitalWrite(13, HIGH);   //keskiviiva
digitalWrite(12, LOW);   //vasen yläreuna
digitalWrite(11, HIGH);   //yläreuna
digitalWrite(10, HIGH);   //oikea yläreuna
digitalWrite(9, HIGH);   //piste
digitalWrite(8, HIGH);   //oikea alareuna
digitalWrite(7, HIGH);   //alareuna
digitalWrite(6, LOW);   //vasen alareuna
}


void L()
{
digitalWrite(13, HIGH);   //keskiviiva
digitalWrite(12, LOW);   //vasen yläreuna
digitalWrite(11, HIGH);   //yläreuna
digitalWrite(10, HIGH);   //oikea yläreuna
digitalWrite(9, HIGH);   //piste
digitalWrite(8, HIGH);   //oikea alareuna
digitalWrite(7, LOW);   //alareuna
digitalWrite(6, LOW);   //vasen alareuna
}


void U()
{
digitalWrite(13, HIGH);   //keskiviiva
digitalWrite(12, HIGH);   //vasen yläreuna
digitalWrite(11, HIGH);   //yläreuna
digitalWrite(10, HIGH);   //oikea yläreuna
digitalWrite(9, HIGH);   //piste
digitalWrite(8, LOW);   //oikea alareuna
digitalWrite(7, LOW);   //alareuna
digitalWrite(6, LOW);   //vasen alareuna
}

void K()
{
digitalWrite(13, LOW);   //keskiviiva
digitalWrite(12, LOW);   //vasen yläreuna
digitalWrite(11, HIGH);   //yläreuna
digitalWrite(10, LOW);   //oikea yläreuna
digitalWrite(9, HIGH);   //piste
digitalWrite(8, HIGH);   //oikea alareuna
digitalWrite(7, LOW);   //alareuna
digitalWrite(6, LOW);   //vasen alareuna
}

void T()
{
digitalWrite(13, LOW);   //keskiviiva
digitalWrite(12, LOW);   //vasen yläreuna
digitalWrite(11, HIGH);   //yläreuna
digitalWrite(10, HIGH);   //oikea yläreuna
digitalWrite(9, HIGH);   //piste
digitalWrite(8, HIGH);   //oikea alareuna
digitalWrite(7, LOW);   //alareuna
digitalWrite(6, LOW);   //vasen alareuna
}


void PISTE()
{
digitalWrite(13, HIGH);   //keskiviiva
digitalWrite(12, HIGH);   //vasen yläreuna
digitalWrite(11, HIGH);   //yläreuna
digitalWrite(10, HIGH);   //oikea yläreuna
digitalWrite(9, LOW);   //piste
digitalWrite(8, HIGH);   //oikea alareuna
digitalWrite(7, HIGH);   //alareuna
digitalWrite(6, HIGH);   //vasen alareuna
}

void viiva()
{
digitalWrite(13, LOW);   //keskiviiva
digitalWrite(12, HIGH);   //vasen yläreuna
digitalWrite(11, HIGH);   //yläreuna
digitalWrite(10, HIGH);   //oikea yläreuna
digitalWrite(9, HIGH);   //piste
digitalWrite(8, HIGH);   //oikea alareuna
digitalWrite(7, HIGH);   //alareuna
digitalWrite(6, HIGH);   //vasen alareuna
}

void R()
{
  digitalWrite(13, HIGH);
  digitalWrite(12, LOW);
  digitalWrite(11, LOW);
  digitalWrite(10, HIGH);
  digitalWrite(9, HIGH);
  digitalWrite(8, HIGH);
  digitalWrite(7, HIGH);
  digitalWrite(6, LOW);
}

void S()
{
  digitalWrite(13, LOW);
  digitalWrite(12, LOW);
  digitalWrite(11, LOW);
  digitalWrite(10, HIGH);
  digitalWrite(9, HIGH);
  digitalWrite(8, LOW);
  digitalWrite(7, LOW);
  digitalWrite(6, HIGH);
}
```

#ROBOTTIKÄSI
````
#include <Servo.h>

const int PinButton1 = 2;  // pin 2   
const int PinButton2 = 6;  // pin 6
int mode = 1;     // case 1 program robot arm. case 2 replay positions 
int bounce = 0;
volatile int buttonPress = 0;
unsigned long lastButtonPressTime = 0;
volatile unsigned long bounceTime = 0;
Servo Arm0Servo;      //servo objects
Servo Arm1Servo;      // Ihave renumbered servos 26 1 2017
Servo Arm2Servo;
Servo Arm3Servo;
int PosArm[4] ;       // array 
int ArmPos[100][4];   // array to hold arm positions up to 100
int PosCount = 0;     //  to count number of positions increased when button pressed
int PosCountMax = 0;  //  number of positions recorded when double button push initiates replay mode
int PosReached = 0;   // used to check that arm has moved from one recorded position to next position
void setup() {  
     for(int i = 0; i <100 ; i++ ){
         for(int p = 0; p <4 ; p++ ){
             ArmPos[i][p] = -1;
         }
     }
    pinMode(PinButton1 , OUTPUT);
  //  digitalWrite(PinButton1 ,LOW);
    pinMode(PinButton2, INPUT); //INPUT_PULLUP
    //  I have made a small change here due to problem using some Arduinos
    //attachInterrupt( digitalPinToInterrupt(PinButton2),ButtonPress , LOW );
    // digitalPinToInterrupt(PinButton2) may not be defined!
    attachInterrupt( 1,ButtonPress , LOW );   // interupt to capture button presses
    // attach servos to relervent pins on arduino nano
    Arm0Servo.attach(12); // grip    90 to 180 open    limits of servo movement
    Arm1Servo.attach(11); // elbow      to 130 up
    Arm2Servo.attach(10); // shoulder   10 to 50 down
    Arm3Servo.attach(9);  // turn    0  to 180 right 
}

void loop() {
  switch(mode){
    case 1 :  //  program robot arm. 1 press to remember position. 2 presses to progress next case 2 replay mode
              // analogRead(pin) that reads poteniometers on training arm
        PosArm[0] = map(analogRead(14),480,1024,180,90); // map (480,1024 value from potentiometer to 180,90 value sent to servo)
        PosArm[1] = map(analogRead(15),100,1000,200,10); //orig 180, 1000, 130, 10
        PosArm[2] = map(analogRead(16),950,300,90,10); //orig 950, 400, 80, 10
        PosArm[3] = map(analogRead(17),0,1024,180,10);
        MoveArm();                          // call method  
        if(buttonPress == 1){               // flag set by interupt when button is pressed          
             buttonPress = 0;               // reset flag 
             if( millis() > (lastButtonPressTime + 1000)){    // only one button press in one secound
                 // record  position of arm PosArm to array[100][] of armpositions        
                 ArmPos[PosCount][0] = PosArm[0];
                 ArmPos[PosCount][1] = PosArm[1];
                 ArmPos[PosCount][2] = PosArm[2];
                 ArmPos[PosCount][3] = PosArm[3];
                 if( PosCount < 100) {      // stop recording if over 100 positions recorded (memory limitations)
                     PosCount++;         
                 }
             }else{                         //  more than one button press
                 mode = 2;                  // go to next phase
                 PosCountMax  = PosCount;   // set number of arm positions recorded
                 PosCount = 0;              // reset count ready to read  arm position array from begining 
             }
        lastButtonPressTime = millis();              
        }
      break;
    case 2 :        // read arm position array
        PosReached = 0;
        for(int i = 0; i <4 ; i++ ){   //adjust servo positions   
            // we move the servos in small steps and the delay(20)  makes arm motion smooth and slow
            if( PosArm[i] > ArmPos[PosCount][i]) PosArm[i] = PosArm[i] - 1;  // if actual position is greater than requird position reduce position by 1
            if( PosArm[i] < ArmPos[PosCount][i]) PosArm[i] = PosArm[i] + 1;  // if actual position is less than required position value increase position valuue by 1
            if( PosArm[i] == ArmPos[PosCount][i]) PosReached++;              // check if servo  has reached required position/angle
        }
        if(PosReached == 4) PosCount++;        // if all 4 servos have reached position  then increase array index (PosCount)to next position in array
        if(PosCount == PosCountMax) PosCount = 0;   //  if end of array reached reset index to 0 and repeat.
        MoveArm();   // physically move arm to updated position, this is broken into small steps
        delay(20);   // pause between moves so over all motion is slowed down
      break;
    default :
      break;
  }    
}

void MoveArm() {   // write arm position data to servos
  for (int i = 0 ; i < 4 ; i++) {
    if (PosArm[i] < 5) PosArm[i] = 5;  // limit servo movement to prevent hitting end stops
    if (PosArm[i] > 175) PosArm[i] = 175;  // servo.write limited 5 - 175  
  }
  Arm0Servo.write(PosArm[0]);
  Arm1Servo.write(PosArm[1]);
  Arm2Servo.write(PosArm[2]);
  Arm3Servo.write(PosArm[3]);
}
void ButtonPress(){   //  interupt to capture button press
    if(micros() > (bounceTime + 3000)){ // debounce timer 
        bounceTime = micros();          // ingnore interupts due to button bounce
        buttonPress = 1;     // flag for button pressed
    }
}
///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
```

#ROBOTTIKÄSI (EEENTHUSIAST)
````
#include <Servo.h>
Servo test;
int AnalogOut = 0;
int NewAnalogOut = 0;
int pin_Button = 2;
int pin_Button_State = 0;
int pin_Button_State_Last = 0;
int storage[200];
int storage_loc = 0;
int recording = 0;

void setup() {
  Serial.begin(9600);
  test.attach(12);
  pinMode(pin_Button, INPUT);
}
// testing
void loop() {
  if (recording == 0) {
  int sensorValue = analogRead(A0);
  NewAnalogOut = map(sensorValue, 0, 1023, 0, 180);
  if (abs(NewAnalogOut - AnalogOut) > 2) {
    test.write(AnalogOut);
    AnalogOut = NewAnalogOut;
  }
  }
  delay(1);
  if ( recording == 1) {
    recording = 1;
    if (storage_loc <200) {
      storage[storage_loc] = NewAnalogOut;
      delay(100);
      Serial.println(storage[storage_loc]);
      storage_loc++;
    }
  } else if (recording > 1) {
    while (1 == 1) {
    storage_loc = 0;
    if (storage_loc < 200 || storage[storage_loc] != 195) {
      test.write(storage[storage_loc]);
      delay(100);
    }
    }
  }

    pin_Button_State = digitalRead(pin_Button);
  if (pin_Button_State != pin_Button_State_Last) {
    if (pin_Button_State == HIGH) {
      recording++;
      if (recording == 2) {
        storage[storage_loc] = 195;
      }
    } else {
    }
    delay(50);
  }
  pin_Button_State_Last = pin_Button_State;
  
}
```

#ROBOTTIKÄSI
```
#include <Servo.h>

const int PinButton1 = 2;  // pin 2   
const int PinButton2 = 3;  // pin 3
int mode = 1;     // case 1 program robot arm. case 2 replay positions 
int bounce = 0;
volatile int buttonPress = 0; //volatile?
unsigned long lastButtonPressTime = 0;
volatile unsigned long bounceTime = 0;
Servo Arm0Servo;      //servo objects
Servo Arm1Servo;      // Ihave renumbered servos 26 1 2017
Servo Arm2Servo;
Servo Arm3Servo;
int PosArm[4] ;       // array 
int ArmPos[100][4];   // array to hold arm positions up to 100
int PosCount = 0;     //  to count number of positions increased when button pressed
int PosCountMax = 0;  //  number of positions recorded when double button push initiates replay mode
int PosReached = 0;   // used to check that arm has moved from one recorded position to next position
void setup() {  
     for(int i = 0; i <100 ; i++ ){
         for(int p = 0; p <4 ; p++ ){
             ArmPos[i][p] = -1;
         }
     }
    pinMode(PinButton1 , OUTPUT);
    digitalWrite(PinButton1 ,LOW);
    pinMode(PinButton2, INPUT_PULLUP);
    //  I have made a small change here due to problem using some Arduinos
    //attachInterrupt( digitalPinToInterrupt(PinButton2),ButtonPress , LOW );
    // digitalPinToInterrupt(PinButton2) may not be defined!
    attachInterrupt( 1,ButtonPress , LOW );   // interupt to capture button presses
    // attach servos to relervent pins on arduino nano
    Arm0Servo.attach(12); // grip    90 to 180 open    limits of servo movement
    Arm1Servo.attach(11); // elbow      to 130 up
    Arm2Servo.attach(10); // shoulder   10 to 50 down
    Arm3Servo.attach(9);  // turn    0  to 180 right 
}

void loop() {
  switch(mode){
    case 1 :  //  program robot arm. 1 press to remember position. 2 presses to progress next case 2 replay mode
              // analogRead(pin) that reads poteniometers on training arm
        PosArm[0] = map(analogRead(14),480,1023,180,90); // map (480,1024 value from potentiometer to 180,90 value sent to servo)
        PosArm[1] = map(analogRead(15),500,1000,130,1);
        PosArm[2] = map(analogRead(16),950,400,110,10);
        PosArm[3] = map(analogRead(17),0,1023,180,10);
        MoveArm();                          // call method  
        if(buttonPress == 1){               // flag set by interupt when button is pressed          
             buttonPress = 0;               // reset flag 
             if( millis() > (lastButtonPressTime + 1000)){    // only one button press in one secound
                 // record  position of arm PosArm to array[100][] of armpositions        
                 ArmPos[PosCount][0] = PosArm[0];
                 ArmPos[PosCount][1] = PosArm[1];
                 ArmPos[PosCount][2] = PosArm[2];
                 ArmPos[PosCount][3] = PosArm[3];
                 if( PosCount < 100) {      // stop recording if over 100 positions recorded (memory limitations)
                     PosCount++;         
                 }
             }else{                         //  more than one button press
                 mode = 2;                  // go to next phase
                 PosCountMax  = PosCount;   // set number of arm positions recorded
                 PosCount = 0;              // reset count ready to read  arm position array from begining 
             }
        lastButtonPressTime = millis();              
        }
      break;
    case 2 :        // read arm position array
        PosReached = 0;
        for(int i = 0; i <4 ; i++ ){   //adjust servo positions   
            // we move the servos in small steps and the delay(20)  makes arm motion smooth and slow
            if( PosArm[i] > ArmPos[PosCount][i]) PosArm[i] = PosArm[i] - 1;  // if actual position is greater than requird position reduce position by 1
            if( PosArm[i] < ArmPos[PosCount][i]) PosArm[i] = PosArm[i] + 1;  // if actual position is less than required position value increase position valuue by 1
            if( PosArm[i] == ArmPos[PosCount][i]) PosReached++;              // check if servo  has reached required position/angle
        }
        if(PosReached == 4) PosCount++;        // if all 4 servos have reached position  then increase array index (PosCount)to next position in array
        if(PosCount == PosCountMax) PosCount = 0;   //  if end of array reached reset index to 0 and repeat.
        MoveArm();   // physically move arm to updated position, this is broken into small steps
        delay(20);   // pause between moves so over all motion is slowed down
      break;
    default :
      break;
  }    
}

void MoveArm() {   // write arm position data to servos
  for (int i = 0 ; i < 4 ; i++) {
    if (PosArm[i] < 5) PosArm[i] = 5;  // limit servo movement to prevent hitting end stops
    if (PosArm[i] > 175) PosArm[i] = 175;  // servo.write limited 5 - 175  
  }
  Arm0Servo.write(PosArm[0]);
  Arm1Servo.write(PosArm[1]);
  Arm2Servo.write(PosArm[2]);
  Arm3Servo.write(PosArm[3]);
}
void ButtonPress(){   //  interupt to capture button press
    if(micros() > (bounceTime + 3000)){ // debounce timer 
        bounceTime = micros();          // ingnore interupts due to button bounce
        buttonPress = 1;     // flag for button pressed
    }
}
```