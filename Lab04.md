## แนวคิดการเขียนโค้ดที่ดี(Simple my dot)
* เวลาเขียนก็มองการทำงานด้วยว่ามันเหมาะสมไหมว่าจะใส่การทำงานในส่วนไหน
* พยายามแยกส่วนการทำงาน
## Intent and Filter
* -เปลี่ยนหน้า Activity 
* Intent intent = new Intent(MainActivity.this, SecondActivity.class);
* -กลับหน้าก่อนหน้า
* finish();
* ถ้าจะให้แสดงหน้าแค่ครั้งเดียวก็ใส่ finish(); .ในหน้าที่มี stratActivity();
* ส่งค่า
* intent.putExtra("keyword",ตัวแปร/ค่า);
* -ดึงค่า
* int x = getIntent().getIntExtra("keyword",0);

* แนะนำให้ใช้ Parcelable มากกว่า Serializable