# ขั้นตอนติดตั้ง Jenkins

## 1. Jenkins Download 
สามารถ Download ได้ที่ [Download Jenkins](https://www.jenkins.io/download/)

## 2 ติดตั้ง Java SE 11  
สามารถ Download ได้ที่ [Download Java 11](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)

จากนั้น สร้าง JENKINS_HOME ที่ variable system
2.1 ไปที่ ค้นหา > พิมพ์ edit the system environment variables
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/install-java-1.png)

2.2 เลือก environment variables
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/install-java-2.png)
2.3 กด New ที่ system variables

2.4 พิมพ์ Variable name เป็น JENKINS_HOME 
 Variable value เป็น path ของ java 11 ในตัวอย่างคือ C:\Program Files\Java\jdk-11.0.10
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/install-java-3.png)
2.5 กด OK ติดตั้งเสร็จเป็นที่เรียบร้อย

## 3 ติดตั้ง Jenkins

3.1 คลิกไฟล์ที่ดาวน์โหลด จากนั้นกด Next
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/install-1.png)
3.2 เลือกที่อยู่ไฟล์ จากนั้นกด Next
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/install-2.png)
3.3 เลือก Run service as LocalSystem (not recommended) จากนั้นกด Next
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/install-3.png)
3.4 กด Test Port ให้มีเครื่องหมายถูก หากไม่มีเครื่องหมายถูกให้เปลี่ยนเลข Port
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/install-4.png)
3.5 เลือกที่อยู่ java 11 ที่ติดตั้งไว้ จากนั้นกด Next
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/install-5.png)
3.6 กด Next
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/install-6.png)
3.7 กด install
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/install-7.png)
3.8 กด Finish จากนั้น จะเปิดบราวเซอร์ขึ้นมาอัตโนมัติ
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/install-8.png)
3.9 ไปที่ Path ที่บอกไว้ จากนั้นเปิดไฟล์ initialAdminPassword ขึ้นมาแล้วคัดลอกรหัสมาวางที่ Administrator password จากนั้นกด continue
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/install-9.png)
3.10 เลือก install suggested plugins จากนั้นรอให้ดาวน์โหลดเสร็จ
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/install-10.png)
3.11 จากนั้นให้กรอก Username, Password, Full name และ Email address จากนั้นกด Save and Contibue
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/install-11.png)
3.12 กด Save and Finish
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/install-12.png)
3.13 กด Start using Jenkins เสร็จเป็นที่เรียบร้อย
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/install-13.png)

# ขั้นตอน การ pull code จาก  github
1. ตั้งชื่อ project แล้วกด freestye project
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/config-1.png)
2. ไปที่ Source Code Management เลือก Git แล้วกรอก url Github และ เปลี่ยน branch เป็น main
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/config-2.png)
3. ไปที่ Build Triggles เลือก Poll SCM แล้วใส่เป็น H * * * * เป็นการ pull code ทุก ๆ 1 ชั่วโมงหลังจาก github มีการ push code ใหม่ แล้วทำการกด save
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/config-3.png)
4. กด build now ไปที่ Workspace จะเห็นไฟล์ต่าง ๆ จาก github
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/config-4.png)

# ขั้นตอนการ รัน python บน jenkins
1. new item และเลือก Pipeline
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/py-1.png)
2. เลือก Pipeline แล้วทำการเขียน code กด save แล้วกด build now
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/py-2.png)
3. ดูผลลัพธ์ที่ console output
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/py-3.png)

# ขั้นตอนการทำ Automate Test (Robotframework)
1. ไปที่ Manage Jenkins แล้วเลือก Manage plugins
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/auto-1.png)
2. กด Avaliable แล้วพิมพ์ที่ช่องค้นหาว่า robot framework จากนั้นกด download now and install after restart
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/auto-2.png)
3. สร้าง project พิมพ์ชื่อ project และเลือก freestyle project จากนั้นกด ok
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/auto-3.png)
4. ไปที่ source code management พิมพ์ url github และ เปลี่ยน branch
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/auto-4.png)
5. ไปที่ build เลือก execute windows batch command จากนั้นพิมพ์ robot test.robot จากนั้นกด save
![](https://github.com/natchaponP/Assignment-1/blob/main/image_jenkins/auto-5.png)