## Design

จาก requirement ได้แบ่งระบบการทำงานออกเป็น 3 ส่วน โดยแบ่งการทำงานดังนี้

1.Center เป็นระบบส่วนกลาง

2.Teller เป็นระบบสาขา

3.IoT เป็นระบบที่ติดตั้งบนอุปกรณ์

## Architecture
จะวางโครงสร้างตาม Document Spring Boot แนะนำ
ตัวอย่าง
```
com
 +- example
     +- myapplication
         +- MyApplication.java
         |
         +- customer
         |   +- Customer.java
         |   +- CustomerController.java
         |   +- CustomerService.java
         |   +- CustomerRepository.java
         |
         +- order
             +- Order.java
             +- OrderController.java
             +- OrderService.java
             +- OrderRepository.java
```

โดยหน้าที่ของแต่ละส่วนจะทำงานต่างกันดังนี้
Repository มีหน้าที่จัดการข้อมูล
Service มีหน้าที่จัดการ Business Logic ต่างๆ
Controller มีหน้าที่จัดการในส่วนของ API request response

## การจัดการ error
จะใช้การดักจับ Exception โดยจะสร้าง Base Exception ขึ้นมาเพื่อใช้ในการ Handler Exception จากนั้น Class Exception ของแต่ละ Service จะ extend Class Base Exception และไป Handler Exception ของตัวเอง ถ้ามีการ throw Exception เกิดขึ้น จะ return Error Response ออกไป

## การ unti test
จะเทสรัะบบ 2 ส่วน โดยจะแบ่งเป็นส่วนของ Controller และ Service จะแบ่ง file ออกเป็น 2 รูปแบบการทำงาน โดยมีการ Test Success และ fail

