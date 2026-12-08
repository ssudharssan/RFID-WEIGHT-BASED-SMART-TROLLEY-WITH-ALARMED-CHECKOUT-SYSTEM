#include <SPI.h>
#include <MFRC522.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include "HX711.h"

// --- Pin Definitions ---
#define RST_PIN 9
#define SS_PIN 10
#define BUZZER_PIN 4
#define BUTTON1_PIN 6
#define BUTTON2_PIN 7
#define TRIG_PIN 8
#define ECHO_PIN 5

// --- RFID Setup ---
MFRC522 mfrc522(SS_PIN, RST_PIN);

// --- OLED Setup ---
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

// --- HX711 Setup ---
#define DT 3
#define SCK 2
HX711 scale;

// --- Product Database (3 sample products) ---
struct Product {
  String name;
  float price;
  float weight;
};

Product products[3] = {
  {"Rice Bag", 250.0, 5.0},
  {"Milk Packet", 40.0, 1.0},
  {"Oil Bottle", 120.0, 2.0}
};

// --- Variables ---
int productCount = 0;
float totalPrice = 0;
bool productScanned = false;
int button2PressCount = 0;

void setup() {
  Serial.begin(9600);
  SPI.begin();
  mfrc522.PCD_Init();

  // OLED init
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println(F("SSD1306 allocation failed"));
    for (;;);
  }
  display.clearDisplay();
  display.setTextSize(2);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(10,20);
  display.println("MKCE MART");
  display.display();
  delay(2000);

  // HX711 init
  scale.begin(DT, SCK);
  scale.set_scale(); // calibrate with known weight
  scale.tare();

  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(BUTTON1_PIN, INPUT_PULLUP);
  pinMode(BUTTON2_PIN, INPUT_PULLUP);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
}

void loop() {
  // --- RFID Check ---
  if (mfrc522.PICC_IsNewCardPresent() && mfrc522.PICC_ReadCardSerial()) {
    productScanned = true;
    digitalWrite(BUZZER_PIN, HIGH);
    delay(200);
    digitalWrite(BUZZER_PIN, LOW);

    // For demo: cycle through 3 products
    static int productIndex = 0;
    Product p = products[productIndex];
    productIndex = (productIndex + 1) % 3;

    productCount++;
    totalPrice += p.price;

    Serial.println("Product Scanned!");
    Serial.print("Name: "); Serial.println(p.name);
    Serial.print("Price: "); Serial.println(p.price);
    Serial.print("Weight: "); Serial.println(p.weight);

    // Display product info
    display.clearDisplay();
    display.setTextSize(1);
    display.setCursor(0,0);
    display.println("Product Scanned:");
    display.println(p.name);
    display.print("Price: Rs ");
    display.println(p.price);
    display.print("Weight: ");
    display.print(p.weight);
    display.println(" Kg");
    display.display();
  }

  // --- Button1: Show Product Count & Total Price ---
  if (digitalRead(BUTTON1_PIN) == LOW) {
    display.clearDisplay();
    display.setTextSize(1);
    display.setCursor(0,0);
    display.print("Products: ");
    display.println(productCount);
    display.print("Total Rs: ");
    display.println(totalPrice);
    display.display();
    delay(300);
  }

  // --- Button2: QR Structure after 2nd press ---
  if (digitalRead(BUTTON2_PIN) == LOW) {
    button2PressCount++;
    display.clearDisplay();
    display.setTextSize(1);
    display.setCursor(0,0);
    if (button2PressCount == 1) {
      display.println("Press again for QR");
    } else if (button2PressCount == 2) {
      display.println("QR Code:");
      display.println("##########");
      display.println("#  MKCE  #");
      display.println("##########");
      button2PressCount = 0; // reset
    }
    display.display();
    delay(300);
  }

  // --- Ultrasonic Check ---
  long duration, distance;
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  duration = pulseIn(ECHO_PIN, HIGH);
  distance = duration * 0.034 / 2;

  if (distance < 20 && !productScanned) {
    digitalWrite(BUZZER_PIN, HIGH);
    delay(500);
    digitalWrite(BUZZER_PIN, LOW);
  }

  delay(100);
}
