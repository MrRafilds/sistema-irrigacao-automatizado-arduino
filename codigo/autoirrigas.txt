#define pinoRele 8 // Define o pino 13 como "pinoRele"
int t=0;
int pinoSensorUmid = A1; 
int sensorTemp = A0;
int valorLido; //VARIÁVEL QUE ARMAZENA O PERCENTUAL DE UMIDADE DO SOLO
float temp;
float tempc;
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
//const int rs= 12, en=11, d4=5, d5=4, d6=3, d7=2;
LiquidCrystal_I2C lcd(0x27, 2, 16);

void setup() {
  pinMode(sensorTemp,INPUT);
  lcd.begin(16,2);
  lcd.backlight();
 Serial.begin(9600);
pinMode(pinoRele, OUTPUT); // Declara o pinoRele como Saída

}
void loop() {
  delay(2000);
  t=t+2; 
  temp=analogRead(sensorTemp);
  valorLido = analogRead(pinoSensorUmid); 
  tempc=(temp*5)/10;
  int Porcento = map(valorLido, 1023, 0, 0, 100);
     Serial.println("_");
     Serial.println("Temperature Logger");
     Serial.print("Time in Seconds= ");
     Serial.println(t);
     Serial.print("Temp in deg Celcius = ");
     Serial.println(tempc);
     Serial.print("Umidade = ");
     Serial.println(Porcento);
     lcd.setCursor(0,0);
     lcd.print("Temp in C = ");
     lcd.println(tempc);
     lcd.setCursor(0,1);
     lcd.print("Umidade = ");
     lcd.println(Porcento);


Serial.print(Porcento); // Imprime o valor em Porcento no monitor Serial

Serial.println("%"); // Imprime o símbolo junto ao valor encontrado

if (Porcento <= 45) { // Se a porcentagem for menor ou igual à
Serial.println("Irrigando a planta ..."); // Imprime a frase no monitor serial
digitalWrite(pinoRele, LOW); // Altera o estado do pinoRele para nível Alto
}

else { // Se não ...
Serial.println("Planta Irrigada ..."); // Imprime a frase no monitor serial
digitalWrite(pinoRele, HIGH); // Altera o estado do pinoRele para nível Baixo
}

     delay(1000);
}
