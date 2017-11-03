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