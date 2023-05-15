const int HRADI = 5;       
const int STEFNA_A = 2;     
const int STEFNA_B = 4;    
const int ECHO = 8; 
const int TRIG = 3; 
int distance = 0;  
int fjarlaegd();  // fall sem sér um fjarlægðamælinguna, skilar fjarlægð í cm. 

void setup() {
  
    Serial.begin(9600); 
    pinMode(TRIG,OUTPUT);
    pinMode(ECHO,INPUT);
    pinMode(HRADI, OUTPUT);
    pinMode(STEFNA_A, OUTPUT);
    pinMode(STEFNA_B, OUTPUT);
    
  
}

void loop () {
    
    distance = fjarlaegd();           // fáum fjarlægðamælingu í cm.
    Serial.print("Fjarlaegd: ");     // til að sjá mælingu í skjánum
    Serial.println(fjarlaegd());     // til að sjá mælingu í skjánum
  
  //   // fjarlægð getur ekki verið mínustala
  //   if(distance < 0
   { 
  //     distance = 0;
  //   ;} 
  
  //   // ef fjarlægð í hlut er minna en 50 cm, má ekki vera neikvæð tala.
  //   if(distance < 50 && distance != 0) {  
  //     // setja sýninguna af stað
  //   } 
   
   if(distance > 10 && distance < 50) {
   haegri(255) 
  ;}
   
  else {
     haegri(150);
      delay(2000);
      vinstri(150);
      delay(2000);
    }
}
}

void stoppa() {
    digitalWrite(STEFNA_A, LOW);
    digitalWrite(STEFNA_B, LOW);
    analogWrite(HRADI, 0);
}

void haegri(int hradi) {
    digitalWrite(STEFNA_A, HIGH);
    digitalWrite(STEFNA_B, LOW);
    analogWrite(HRADI, hradi);
}

void vinstri(int hradi) {
    digitalWrite(STEFNA_A, LOW);
    digitalWrite(STEFNA_B, HIGH);
    analogWrite(HRADI, hradi);
}

int fjarlaegd() {
  
    // sendir út púlsa
    digitalWrite(TRIG,LOW);
    delayMicroseconds(2); // of stutt delay til að skipta máli
    digitalWrite(TRIG,HIGH);
    delayMicroseconds(10); // of stutt delay til að skipta máli
    digitalWrite(TRIG,LOW);

    // mælt hvað púlsarnir voru lengi að berast til baka
    return (int)pulseIn(ECHO,HIGH)/58.0; // deilt með 58 til að breyta í cm
  
}
