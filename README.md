# NC Coffee - Expo

แอปสั่งกาแฟ 3 หน้าจอตามใบงานชิ้นงานที่ 4

## วิธีใช้กับโปรเจกต์ Expo ใหม่

เปิด CMD ในโฟลเดอร์ที่ต้องการเก็บงาน แล้วรันทีละคำสั่ง:

```bash
npx create-expo-app@latest coffee-order-05 --template blank
cd coffee-order-05
npx expo install @react-navigation/native @react-navigation/native-stack react-native-screens react-native-safe-area-context
```

คัดลอกไฟล์ `App.js` จากโฟลเดอร์นี้ ไปวางทับ `App.js` ใน `coffee-order-05`

จากนั้นรัน:

```bash
npx expo start
```

เปิด Expo Go บนมือถือแล้วสแกน QR Code หรือกด `a` เพื่อเปิด Android Emulator

## ถ้ามีโปรเจกต์ Expo อยู่แล้ว

เปิด CMD ในโฟลเดอร์โปรเจกต์เดิม แล้วติดตั้ง:

```bash
npx expo install @react-navigation/native @react-navigation/native-stack react-native-screens react-native-safe-area-context
```

จากนั้นนำ `App.js` ในชุดนี้ไปแทนไฟล์ `App.js` เดิม แล้วรัน `npx expo start`

## ฟังก์ชันในแอป

- หน้า Home แสดง 4 เมนูด้วย `MENUS.map()`
- แตะเมนูเพื่อเปิด Detail และส่งข้อมูลด้วย `navigation.navigate('Detail', { item })`
- เลือกจำนวน 1-10 แก้ว พร้อมคำนวณยอดรวม
- สั่งซื้อโดยส่ง `name`, `qty`, `total` ไปหน้า Order ผ่าน params
- ปุ่มเลือกเมนูอื่นใช้ `navigation.goBack()`
- ปุ่มกลับหน้าเมนูใช้ `navigation.popToTop()`
