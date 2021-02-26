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
<br><img src="image_jenkins/install-3.png" width="500"/><br><br>
3.4 กด Test Port ให้มีเครื่องหมายถูก หากไม่มีเครื่องหมายถูกให้เปลี่ยนเลข Port
<br><img src="image_jenkins/install-4.png" width="500"/><br><br>
3.5 เลือกที่อยู่ java 11 ที่ติดตั้งไว้ จากนั้นกด Next
<br><img src="image_jenkins/install-5.png" width="500"/><br><br>
3.6 กด Next
<br><img src="image_jenkins/install-6.png" width="500"/><br><br>
3.7 กด install
<br><img src="image_jenkins/install-7.png" width="500"/><br><br>
3.8 กด Finish จากนั้น จะเปิดบราวเซอร์ขึ้นมาอัตโนมัติ
<br><img src="image_jenkins/install-8.png" width="500"/><br><br>
3.9 ไปที่ Path ที่บอกไว้ จากนั้นเปิดไฟล์ initialAdminPassword ขึ้นมาแล้วคัดลอกรหัสมาวางที่ Administrator password จากนั้นกด continue
<br><img src="image_jenkins/install-9.png" width="500"/><br><br>
3.10 เลือก install suggested plugins จากนั้นรอให้ดาวน์โหลดเสร็จ
<br><img src="image_jenkins/install-10.png" width="500"/><br><br>
3.11 จากนั้นให้กรอก Username, Password, Full name และ Email address จากนั้นกด Save and Contibue
<br><img src="image_jenkins/install-11.png" width="500"/><br><br>
3.12 กด Save and Finish
<br><img src="image_jenkins/install-12.png" width="500"/><br><br>
3.13 กด Start using Jenkins เสร็จเป็นที่เรียบร้อย
<br><img src="image_jenkins/install-13.png" width="500"/><br><br>