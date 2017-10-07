## FRAGMENT
* อยู่ใน activity (ViewGroup - parent   for Fragment View)
* มี lifecycle ของตัวเอง
* เมื่อ fragment ซ้อนกันเยอะๆ user จะไม่เห็น 
* ถ้าใช้ add จะทำการเพิ่ม fragment ขึ้นไปบน stack เฉพาะของตัว fragment เอง (เห็นภาพซ้อนกัน)
* Replace จะทำการ pop fragment ตัวบนสุด และเอาตัวเองพร้มสีของพื้นหลังของ activity มาวางข้างบนสุดของ stack
* Backstact จะเรียงซ้อนกันเป็นชั้นๆ

* https://youtu.be/Qc8hvBiiLPk

## Lifecycle
* เปรียบเทียบกับ Activity 
![](http://2.bp.blogspot.com/-wQO0DNOQNxE/VGEio4EdxkI/AAAAAAAAqTY/xZG0qXbbxik/s1600/001.jpg)

* Lifecycle FRAGMENT
![](http://1.bp.blogspot.com/-pJ8YfeTRpnQ/VGHxKkd1dPI/AAAAAAAAqUU/fXqV-VBBunk/s1600/005.jpg)

## Source
* http://www.akexorcist.com/2014/11/lets-fragment-lifecycle.html
