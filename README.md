/*
 * پروژه ردیاب هوشمند خودرو با ESP8266 و SIM808
 * شرکت: هوشمندسازی صنعت امید
 * تاریخ به‌روزرسانی: 2024-08-02
 *
 * ===== تغییرات کلیدی در این نسخه =====
 * 1. رفع مشکل عدم پاسخ به پیامک‌ها:
 * - مقایسه دستورات پیامکی با استفاده از indexOf() برای پایداری بیشتر جایگزین شد.
 * 2. افزودن منطق فعال‌سازی اولیه:
 * - سیستم در ابتدا غیرفعال است و هشداری ارسال نمی‌کند.
 * - مدیر باید با ارسال دستور "فعال سازی"، سیستم هشدار را به کار بیندازد.
 * - تا قبل از فعال‌سازی، سایر دستورات کار نمی‌کنند.
*/

#include <SoftwareSerial.h>

// ========== تنظیمات اصلی ==========
const char* ADMIN_NUMBER = "+989390886132"; // !!! شماره مدیر را با فرمت بین‌المللی اینجا وارد کنید
const String COMPANY_NAME = "\n(هوشمندسازی صنعت امید)";

// تعریف پین‌های سنسورها و رله
const int DOOR_SENSOR_PIN = D1;
const int IGNITION_PIN = D2;
const int SHOCK_SENSOR_PIN = D3;
const int ENGINE_RELAY_PIN = D4;

// تعریف پین‌های ارتباط سریال با ماژول SIM808
SoftwareSerial sim808(D6, D5); // RX:D6, TX:D5

// ========== متغیرهای سراسری برای نگهداری وضعیت‌ها ==========
bool systemActive = false;  // *** جدید: وضعیت کلی سیستم، در ابتدا غیرفعال است
bool alertsEnabled = true;  // وضعیت هشدارها (پس از فعال‌سازی سیستم)
bool engineStopped = false;
String gpsLocation = "N/A";

// متغیرها برای جلوگیری از ارسال پیام‌های تکراری
unsigned long lastDoorAlertTime = 0;
unsigned long lastIgnitionAlertTime = 0;
unsigned long lastShockAlertTime = 0;
const long alertInterval = 60000; // 60 ثانیه

bool lastDoorState = HIGH;
bool lastIgnitionState = LOW;

// ========== تابع Setup: اجرا در ابتدای برنامه ==========
void setup() {
  Serial.begin(9600);
  Serial.println("Starting Car Tracker System...");

  sim808.begin(9600);

  pinMode(DOOR_SENSOR_PIN, INPUT_PULLUP);
  pinMode(IGNITION_PIN, INPUT);
  pinMode(SHOCK_SENSOR_PIN, INPUT);
  pinMode(ENGINE_RELAY_PIN, OUTPUT);
  digitalWrite(ENGINE_RELAY_PIN, LOW); // رله در ابتدا خاموش

  delay(3000);
  initializeSIM808();
}

// ========== تابع Loop: اجرای مداوم ==========
void loop() {
  checkSIM808(); // همیشه ورودی سیم‌کارت را چک کن

  // فقط در صورتی که سیستم توسط مدیر فعال شده باشد، سنسورها را چک کن
  if (systemActive) {
    checkSensors();
  }

  // موقعیت GPS را همیشه در پس‌زمینه به‌روز کن تا آماده باشد
  static unsigned long lastGpsUpdateTime = 0;
  if (millis() - lastGpsUpdateTime > 30000) {
    updateGpsLocation();
    lastGpsUpdateTime = millis();
  }
}

// ========== توابع اصلی ==========

void initializeSIM808() {
  Serial.println("Initializing SIM808...");
  sendATCommand("AT", "OK", 1000);
  sendATCommand("ATE0", "OK", 1000);
  sendATCommand("AT+CMGF=1", "OK", 1000);
  sendATCommand("AT+CNMI=2,2,0,0,0", "OK", 1000);
  sendATCommand("AT+CSCS=\"UCS2\"", "OK", 1000);
  sendATCommand("AT+CSMP=17,167,0,25", "OK", 1000);

  Serial.println("Turning on GPS...");
  sendATCommand("AT+CGNSPWR=1", "OK", 2000);
  delay(1000);
  updateGpsLocation();

  Serial.println("System is ready. Waiting for activation command.");
  // به مدیر اطلاع بده که سیستم آماده است و منتظر فعال‌سازی است
  sendPersianSMS(ADMIN_NUMBER, "ردیاب آماده است. برای فعال سازی سیستم هشدار، دستور 'فعال سازی' را ارسال کنید." + COMPANY_NAME);
}

void checkSensors() {
  // این تابع فقط زمانی اجرا می‌شود که systemActive و alertsEnabled هر دو true باشند
  if (!alertsEnabled) return;

  // 1. بررسی سنسور درب
  if (digitalRead(DOOR_SENSOR_PIN) == LOW && lastDoorState == HIGH) {
    if (millis() - lastDoorAlertTime > alertInterval) {
      Serial.println("Door opened! Sending alert...");
      makeAlertCall(ADMIN_NUMBER, 10000);
      updateGpsLocation();
      String msg = "هشدار‼️: درب خودرو باز شد!\nموقعیت:\n" + gpsLocation + COMPANY_NAME;
      sendPersianSMS(ADMIN_NUMBER, msg);
      lastDoorAlertTime = millis();
    }
  }
  lastDoorState = digitalRead(DOOR_SENSOR_PIN);

  // 2. بررسی روشن شدن خودرو
  if (digitalRead(IGNITION_PIN) == HIGH && lastIgnitionState == LOW) {
    if (millis() - lastIgnitionAlertTime > alertInterval) {
      Serial.println("Ignition ON! Sending alert...");
      makeAlertCall(ADMIN_NUMBER, 10000);
      updateGpsLocation();
      String msg = "هشدار‼️: خودرو روشن شد!\nموقعیت:\n" + gpsLocation + COMPANY_NAME;
      sendPersianSMS(ADMIN_NUMBER, msg);
      lastIgnitionAlertTime = millis();
    }
  }
  lastIgnitionState = digitalRead(IGNITION_PIN);

  // 3. بررسی سنسور ضربه
  if (digitalRead(SHOCK_SENSOR_PIN) == HIGH) {
    if (millis() - lastShockAlertTime > alertInterval) {
      Serial.println("Shock detected! Sending alert...");
      makeAlertCall(ADMIN_NUMBER, 10000);
      updateGpsLocation();
      String msg = "هشدار‼️: ضربه به خودرو وارد شد!\nموقعیت:\n" + gpsLocation + COMPANY_NAME;
      sendPersianSMS(ADMIN_NUMBER, msg);
      lastShockAlertTime = millis();
    }
  }
}

void checkSIM808() {
  if (sim808.available()) {
    String response = sim808.readString();
    Serial.print("SIM808 Response: ");
    Serial.println(response);

    if (response.indexOf("+CMT:") != -1) {
      handleIncomingSMS(response);
    } else if (response.indexOf("RING") != -1) {
      handleIncomingCall(response);
    }
  }
}

void handleIncomingSMS(String sms) {
  int startIndex = sms.indexOf("\",\"") + 3;
  int endIndex = sms.indexOf("\",\"", startIndex);
  String senderNumber = sms.substring(startIndex, endIndex);

  if (senderNumber == ADMIN_NUMBER) {
    int msgStartIndex = sms.lastIndexOf("\n") + 1;
    String msgContent = sms.substring(msgStartIndex);
    msgContent.trim();

    Serial.print("Command from admin: '");
    Serial.print(msgContent);
    Serial.println("'");

    // *** جدید: دستور فعال‌سازی سیستم
    if (msgContent.indexOf("فعال سازی") != -1) {
      if (!systemActive) {
        systemActive = true;
        alertsEnabled = true; // با فعال‌سازی، هشدارها هم به طور پیش‌فرض روشن می‌شوند
        sendPersianSMS(ADMIN_NUMBER, "سیستم هشدار ردیاب فعال شد." + COMPANY_NAME);
      } else {
        sendPersianSMS(ADMIN_NUMBER, "سیستم از قبل فعال است." + COMPANY_NAME);
      }
      return; // از ادامه بررسی دستورات خارج شو
    }

    // اگر سیستم فعال نیست، به هیچ دستور دیگری پاسخ نده
    if (!systemActive) {
      sendPersianSMS(ADMIN_NUMBER, "سیستم غیرفعال است. ابتدا دستور 'فعال سازی' را ارسال کنید." + COMPANY_NAME);
      return;
    }

    // دستورات دیگر فقط زمانی کار می‌کنند که سیستم فعال باشد
    if (msgContent.indexOf("موقعیت") != -1) {
      updateGpsLocation();
      sendPersianSMS(ADMIN_NUMBER, "موقعیت فعلی:\n" + gpsLocation + COMPANY_NAME);
    } else if (msgContent.indexOf("توقف") != -1) {
      engineStopped = true;
      digitalWrite(ENGINE_RELAY_PIN, HIGH);
      sendPersianSMS(ADMIN_NUMBER, "دستور توقف خودرو ارسال شد." + COMPANY_NAME);
    } else if (msgContent.indexOf("حرکت") != -1) {
      engineStopped = false;
      digitalWrite(ENGINE_RELAY_PIN, LOW);
      sendPersianSMS(ADMIN_NUMBER, "اجازه حرکت خودرو صادر شد." + COMPANY_NAME);
    } else if (msgContent.indexOf("هشدار خاموش") != -1) {
      alertsEnabled = false;
      sendPersianSMS(ADMIN_NUMBER, "هشدارهای ردیاب غیرفعال شد." + COMPANY_NAME);
    } else if (msgContent.indexOf("هشدار روشن") != -1) {
      alertsEnabled = true;
      sendPersianSMS(ADMIN_NUMBER, "هشدارهای ردیاب فعال شد." + COMPANY_NAME);
    } else if (msgContent.indexOf("وضعیت") != -1) {
      updateGpsLocation();
      String status = "وضعیت دستگاه:\n";
      status += "سیستم: " + String(systemActive ? "فعال" : "غیرفعال") + "\n";
      status += "موتور: " + String(engineStopped ? "متوقف" : "عادی") + "\n";
      status += "هشدارها: " + String(alertsEnabled ? "فعال" : "غیرفعال") + "\n";
      status += "موقعیت:\n" + gpsLocation + COMPANY_NAME;
      sendPersianSMS(ADMIN_NUMBER, status);
    }
  } else {
    Serial.println("SMS from unknown number. Ignoring.");
  }
  // همیشه پیامک‌های خوانده شده را پاک کن تا حافظه پر نشود
  sendATCommand("AT+CMGDA=\"DEL ALL\"", "OK", 5000);
}


void handleIncomingCall(String response) {
  if (response.indexOf(ADMIN_NUMBER) != -1) {
    Serial.println("Call from admin. Answering for listening-in...");
    sendATCommand("ATA", "OK", 2000);
  } else {
    Serial.println("Call from another number. Rejecting...");
    sendATCommand("ATH", "OK", 2000);
  }
}

void updateGpsLocation() {
  String response = sendATCommand("AT+CGNSINF", "+CGNSINF:", 2000, true);
  if (response.indexOf("+CGNSINF: 1,1,") != -1) {
    String data = response.substring(response.indexOf("1,1,") + 4);
    int firstComma = data.indexOf(',');
    int secondComma = data.indexOf(',', firstComma + 1);
    String lat = data.substring(firstComma + 1, secondComma);
    String lon = data.substring(secondComma + 1, data.indexOf(',', secondComma + 1));
    gpsLocation = "https://maps.google.com/maps?q=" + lat + "," + lon;
    Serial.print("GPS Location Updated: ");
    Serial.println(gpsLocation);
  } else {
    Serial.println("GPS not fixed yet.");
    gpsLocation = "در حال دریافت سیگنال GPS...";
  }
}

// ========== توابع کمکی (بدون تغییر) ==========

void sendPersianSMS(const char* number, String text) {
  String ucs2Number = stringToUCS2(number);
  String ucs2Text = stringToUCS2(text);

  sendATCommand("AT+CMGS=\"" + ucs2Number + "\"", ">", 2000);
  sim808.print(ucs2Text);
  delay(100);
  sim808.write(0x1A); // Ctrl+Z

  String response = "";
  long startTime = millis();
  while(millis() - startTime < 5000) {
    if(sim808.available()) {
      response += sim808.readString();
    }
  }
  Serial.println("SMS Send Response: " + response);
}

void makeAlertCall(const char* number, int durationMs) {
  Serial.print("Making an alert call to: ");
  Serial.println(number);
  sim808.println("ATD" + String(number) + ";");
  
  // منتظر پاسخ برای چند ثانیه
  long startTime = millis();
  String response = "";
  while(millis() - startTime < 8000) {
    if(sim808.available()) {
      response += sim808.readString();
    }
    if (response.indexOf("OK") != -1 || response.indexOf("NO CARRIER") != -1 || response.indexOf("ERROR") != -1) {
      break;
    }
  }
  
  if (response.indexOf("OK") != -1) {
    Serial.println("Call established. Waiting...");
    delay(durationMs);
  } else {
    Serial.println("Failed to make call.");
  }
  sendATCommand("ATH", "OK", 2000); // قطع تماس
  Serial.println("Alert call ended.");
}


String stringToUCS2(String text) {
  String result = "";
  for (unsigned int i = 0; i < text.length(); i++) {
    char c1 = text.charAt(i);
    if (c1 < 0x80) {
      char buffer[5];
      sprintf(buffer, "%04X", c1);
      result += buffer;
    } else {
      char c2 = text.charAt(++i);
      int val = ((c1 & 0x1F) << 6) | (c2 & 0x3F);
      char buffer[5];
      sprintf(buffer, "%04X", val);
      result += buffer;
    }
  }
  return result;
}

String sendATCommand(String cmd, String ack, int timeout, bool returnFullResponse) {
  String response = "";
  sim808.println(cmd);
  long startTime = millis();
  while (millis() - startTime < timeout) {
    if (sim808.available()) {
      response += sim808.readString();
    }
    if (response.indexOf(ack) != -1) {
      break;
    }
  }
  return response;
}

bool sendATCommand(String cmd, String ack, int timeout) {
  sim808.println(cmd);
  String response = "";
  long startTime = millis();
  while (millis() - startTime < timeout) {
    if (sim808.available()) {
      response += sim808.readString();
    }
  }
  return (response.indexOf(ack) != -1);
} دستورات  این کد رو بفرست و اپر مشکلی داره بگو
