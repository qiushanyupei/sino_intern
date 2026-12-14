Flash 物理上划分为多个逻辑分区：uboot、kernel、rootfs、app、data、backup 等，每个分区有独立起始地址 + 大小。<br>
可以烧录多个文件，但是要在不同分区，否则会覆盖<br>
在欣诺，双科云豹扣卡正面的flash和imu相关，扣卡背面的flash和imu不相关<br>
欣诺嵌入式设备常用Flash<br>
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/50d36676-f1f5-4231-ba98-bc905646ad2e" /><br>
常见于嵌入式设备，用于存放 U-Boot、启动固件等。通常是小容量的独立芯片。<br>
