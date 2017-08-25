## Building a View and MVC
```
layout ไม่ควรซ้อนกันเกิน 3 ชั้น ไม่งั้นจะซับซ้อนเกินไป และกิน resource

```
### MVC
```
-Model เก็บข้อมูล,ดึงข้อมูลมาเก็บ
-View เอาข้อมูลจาก model มาแสดงผล มีหน้าที่แค่แสดงผลไม่สามารถตัดสินใจในการแสดงผลได้
-Controller ดักจับ event จากผู้ใช้งาน และควบคุมการทำงาน

```
### Android Home
```
Android SDK Location
copy path
---terminal---
cd path
cd tools
cd bin
./uiautomatorviewer
//วิธีดูการจัดlayout ของแอพ
--------------
```
### Layout Inspector
```
Android Studio --> tools --> Android --> Layout Inspector
```
### การทำงาน
```
ทำงานแบบ Asynchronous โดยมี Main Thread และ Background Thread
Background Thread จะทำส่วน Blocking Operation อยู่เบื้องหลัง 
***android oreo ต้องระวังอันนี้***
```
### UI/UX Library
```
https://github.com/wasabeef/awesome-android-ui
https://android-arsenal.com/
```