#  Android storage
*  SQLite Cheat sheet
*  ORMLite
*  realm
*  ROOM

## Shared Preferences
```
Shared Preferences เป็นคลาสที่ใช้สำหรับเก็บข้อมูลถาวรที่เป็นค่าของตัวแปรธรรมดาๆ 
อย่างเช่น Boolean Integer หรือ Float เป็นต้น ดังนั้นอยากจะเก็บค่าของตัวแปรก็แนะนำ
ให้ใช้คลาสตัวนี้แทน
โดย Shared Preferences จะมีอยู่ด้วยกันสองแบบคือ Shared Preferences กับ Preferences
```
![](http://3.bp.blogspot.com/-Iqc8X1Hyrk8/VAfVLGAJa9I/AAAAAAAAmtY/11vJEa_wVZs/s1600/001.png)
* Shared Preference จะเป็นการเก็บข้อมูลตัวแปรที่สามารถดึงไปใช้งานที่ไหนก็ได้ภายในแอปพลิเคชันนั้นๆ 
ดังนั้นถ้าจะส่งข้อมูลระหว่าง Activity ก็ใช้ Shared Preferences ได้เหมือนกันนะ เช่น 
Activity A เก็บข้อมูลบางอย่าง แล้วให้ Activity B ดึงขึ้นมาใช้งาน เป็นต้น 
แต่ทว่าส่งผ่าน Extras ของ Intent นั้นง่ายกว่า

* Preferences จะเป็นการเก็บข้อมูลตัวแปรที่ใช้งานได้เฉพาะที่ที่เรียกใช้เท่านั้น เช่น 
Activity A สร้าง Preferences เก็บค่าบางอย่างไว้ เมื่อ Activity B จะดึงค่าที่ Activity A เก็บไว้ก็จะไม่สามารถทำได้

## RoomDatabase

![](https://developer.android.com/images/topic/libraries/architecture/room_architecture.png)
```
Room’s core components
- Database
- Entity
- DAO
```
### Database
```
@Database
คลาสที่เอาไว้สร้างฐานข้อมูล ซึ่งจะมีการกำหนดรายการ Entity, 
หมายเลขเวอร์ชันของฐานข้อมูล และรายการของ DAO
เป็น abstract class
```
### Entity
```
@Entity(tableName = "MESSAGE_INFO") >> ตั้งชื่อ table ในที่นี้ตั้งว่า MESSAGE_INFO
คลาสของฟิลด์ข้อมูลที่ต้องการจะเก็บลงในฐานข้อมูล ซึ่งจะอยู่ในรูปของ POJO นั้นเอง
```
### DAO
```
คลาสที่เอาไว้กำหนดวิธีการที่เข้าถึงฐานข้อมูลโดยใช้ SQL Command ในการผูกคำสั่งเข้ากับแต่ละ method 
เช่น การเพิ่ม/ลบ หรือแก้ไข ข้อมูล (CRUD) มี 1 class/entity
```
> อย่าลืมเพิ่ม implementation "android.arch.persistence.room:runtime:1.0.0-rc1"
           annotationProcessor "android.arch.persistence.room:compiler:1.0.0-rc1"
ใน build.gradle(app)
## ETC
* https://developer.android.com/topic/libraries/architecture/room.html?
* https://medium.com/20scoops-cnx/android-%E0%B8%AA%E0%B8%96%E0%B8%B2%E0%B8%9B%E0%B8%B1%E0%B8%95%E0%B8%A2%E0%B8%81%E0%B8%A3%E0%B8%A3%E0%B8%A1%E0%B8%82%E0%B8%AD%E0%B8%87%E0%B9%81%E0%B8%AD%E0%B8%99%E0%B8%94%E0%B8%A3%E0%B8%AD%E0%B8%A2%E0%B8%94%E0%B9%8C-%E0%B8%95%E0%B8%AD%E0%B8%99%E0%B8%97%E0%B8%B5%E0%B9%88-4-room-persistence-library-b6bf7b18caaf
* http://www.akexorcist.com/2014/09/android-shared-preferences.html