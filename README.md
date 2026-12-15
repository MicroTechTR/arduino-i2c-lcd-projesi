#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// SimulIDE'de A0, A1, A2 pinleri GND'ye bağlıyken I2C adresi 0x20'dir.
// (Gerçek fiziksel modülde çalışmazsa bu değeri 0x27 yap)
LiquidCrystal_I2C lcd(0x20, 16, 2);

void setup() {
  lcd.init();        // LCD ekranı başlat
  lcd.backlight();   // Arka ışığı aç
  
  // 1. Satır (2. sütundan başlayarak ortalı yazar)
  lcd.setCursor(2, 0);
  lcd.print("MicroTech_TR");
  
  // 2. Satır
  lcd.setCursor(4, 1);
  lcd.print("Abone Ol");
}

void loop() {
  // Sabit yazı için döngü içi boş bırakıldı
}
