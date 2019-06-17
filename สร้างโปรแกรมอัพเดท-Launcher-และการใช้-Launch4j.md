Launcher สามารถอัพเดทระบบเกมได้ แต่ launcher ก็ควรมีระบบอัพเดทในกรณีต่างๆ เช่นแก้ไขการตั้งค่าหรือ GUI

## hydra-updater

hydra-updater เป็นโปรเจกต์ที่ใช้ในการเปิดและอัพเดท launcher เช่นทำให้ launcher ใช้ IPv4

hydra-updater จะเทียบรุ่นของ launcher โดยการเปิด launcher ด้วยอาร์กิวเมนต์ที่ให้ launcher พิมพ์รุ่นออกมาและนำออกมาเทียบกับเซิร์ฟเวอร์ต้นทาง หากมีค่าไม่ตรงกันหรือไฟล์ไม่มีอยู่ hydra-updater จะทำการดาวน์โหลดไฟล์ launcher จากเซิร์ฟเวอร์มาทับแทน

### วิธีการตั้งค่าฝั่ง Launcher

ใน `build.gradle` จะมีตัวแปร `version` ที่แสดงถึงรุ่นของ namtium อยู่ ซึ่งสามารถแก้ไขให้เป็นรุ่นต่างๆ ได้ตามที่ต้องการ เช่น `1.2-ExampleServer-1` ซึ่งในที่นี้ `1.2` คือรุ่นของ namtium และ `ExampleServer` จะเป็นชื่อที่ตั้งขึ้นมาเองที่อาจเป็นชื่อเซิร์ฟเวอร์ ส่วนเลข `1` จะเป็นรุ่น launcher สำหรับเซิร์ฟเวอร์นั้นๆ ตัวแปรนี้สามารถแก้เป็นอะไรก็ได้แต่ควรจะยึดถือหลักเกณฑ์นี้หากซอร์ซโค้ดไม่ต่างจาก namtium มาก

### วิธีการตั้งค่าฝั่งเซิร์ฟเวอร์

ฝั่งเซิร์ฟเวอร์จะต้องแก้ไขไฟล์ `version` ให้มีค่าเหมือนกับตัวแปร `version` ใน `build.gradle` โดยไม่มีการแบ่งบรรทัดใหม่ และทำการอัพโหลดไฟล์ JAR ของ launcher ไปบนเซิร์ฟเวอร์ โดยตั้งชื่อเป็น `launcher.jar`

### วิธีการตั้งค่าฝั่ง hydra-updater

ทำการดาวน์โหลดซอร์สโค้ด hydra-updater [(GitHub)](https://github.com/lion328/hydra-updater) ในไฟล์ `src/main/resources/com/lion328/hydra/updater/resources/config.properties` โดยทำการตั้งค่า
- `remoteVersionUrl` คือ URL ไฟล์แสดงถึงรุ่นที่อยู่บนเซิร์ฟเวอร์ ในที่นี้ให้เป็นไฟล์ `version`
- `remoteLauncherUrl` คือ URL ไฟล์ launcher ที่อยู่บนเซิร์ฟเวอร์ ในที่นี้ให้เป็นไฟล์ `launcher.jar`
- `localLauncherFile` คือตำแหน่งไฟล์ launcher ที่อยู่ในเครื่องของผู้เล่น
- `getVersionLauncherArguments` คืออาร์กิวเมนต์โปรแกรมของ launcher ที่ใช้ในการพิมพ์ข้อความที่แสดงถึงรุ่นออกมา ซึ่ง namtium จะใช้ `--version`
- `launchWithIPv4` บอกถึงการบังคับให้ launcher ต้องเปิดด้วยอาร์กิวเมนต์ `-Djava.net.preferIPv4Stack=true` ซึ่งช่วยแก้ปัญหาเรื่องระบบการเชื่อมต่อของ launcher ในบางกรณี
- ตัวแปรการตั้งค่าทุกตัวยกเว้น `launchWithIPv4` จะสามารถใช้ข้อความพิเศษ `${appdata}` และ `${timestamp}` ซึ่งแตกเป็นตำแหน่ง `AppData` หรือ Home และเวลาขณะที่ launcher กำลังวิเคราะห์ไฟล์ตั้งค่าเป็น Unix time ในหน่วยมิลลิวินาที ซึ่งอาจมีค่าไม่เหมือนกันในการใช้งานกับตัวแปรที่ต่างกัน ตามลำดับ
จากนั้นทำการบิวด์โปรเจกต์ ซึ่งเป็นกระบวนการที่คล้ายกันกับการบิวด์ namtium

### ทำให้ hydra-updater เป็นไฟล์ EXE ด้วย Launch4j

1. ทำการติดตั้ง Launch4j [(เว็บไซต์)](http://launch4j.sourceforge.net/)
2. เปิด Launch4j และเปิดไฟล์ `l4j.xml` ใน hydra-updater ขึ้นมา
3. ปรับเปลี่ยนการตั้งค่าตามที่ต้องการ เช่นไอคอน
    - หากนำไฟล์ไอคอนชนิด `.ICO` มาใส่ในโฟลเดอร์ของ hydra-updater ในชื่อ `favicon.ico` ก็จะทำให้ได้ไอคอนนั้นๆ
4. กด `Build wrapper` หากสำเร็จจะได้ไฟล์ใน `build\libs\updater.exe` และใช้ไฟล์นี้ในการแจกจ่าย launcher ให้ผู้อื่น
    - แนะนำให้ใส่ไฟล์นี้ในโฟลเดอร์เกมใน `HydraLauncherMC` และตั้งชื่อว่า `updater.exe` และสร้าง shortcut แทน เพราะจะสามารถใช้ launcher มาอัพเดท hydra-updater ได้ (ใน namtium 1.3)