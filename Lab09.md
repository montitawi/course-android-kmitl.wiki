#  Android storage
*  SQLite Cheat sheet
*  ORMLite
*  realm
*  ROOM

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