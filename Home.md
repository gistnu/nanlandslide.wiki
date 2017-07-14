# Welcome to the Nan basin landslide wiki!
## Let's track
### Week 1: 3/07/2017 - 9/07/2017
- [X] ปรับปรุง Service ข้อมูลน้ำฝนเนื่องจากมีบางสถานีตรวจวัดไม่มีค่าการตรวจวัด 
- [X] วิเคราะห์ข้อมูลพื้นที่เสี่ยงภัยดินถล่มในลุ่มน้ำน่านบน Desktop เพื่อทดสอบความถูกต้องของแบบจำลอง
- [X] ออกแบบและพัฒนาระบบสำหรับการวิเคราะห์พื้นที่เสี่ยงภัยดินถล่มอัตโนมัติในพื้นที่ลุ่มน้ำน่าน
- [X] ดำเนินการติดตั้งระบบ Python, PotgreSQL/PostGIS, GRASS, QGIS, GeoServer, ZOO Kernel, ZOO Service (WPS Platform)
 
### Week 2: 10/07/2017 - 16/07/2017
* [X] วิเคราะห์พื้นที่เสี่ยงดินถล่ม โดยใช้วิธีการแบบจำลองทวิ(Binary model) อ้างอิงแบบจำลองจากงานวิจัยของ([ชฎาและคณะ,2550](http://stdb.most.go.th/research_detail.aspx?ResearchId=77932)).
* [X] วิเคราะห์ Flow accumulate โดยใช้โมดูล r.watershed (https://grass.osgeo.org/grass72/manuals/r.watershed.html)
* [X] วิเคราะห์ลักษณะภูมิประเทศ(Landform) โดยใช้โมดูล r.geomorphon (https://grass.osgeo.org/grass72/manuals/addons/r.geomorphon.html)
* [X] สกัดเอาหมู่บ้านที่ตกอยู่ในพื้ื้นที่ลาดชันเชิงเขา (Slope) โดยใช้วิธีการ ([Link](https://github.com/chingchai/landslides/blob/master/scripts/grass_strart.sh#L145))
* [X] เพิ่ม service ข้อมูลเรดาร์ตรวจอากาศรัศมี 240 กิโลเมตร จ.พิษณุโลก และจ.น่าน แบบอัตโนมัติ เพื่อเป็นข้อมูลประกอบ [Link](https://github.com/chingchai/landslides/blob/master/map/ng-controller.js#L5))
* [X] นำระบบที่อยู่ในระหว่างการพัฒนา (alpha stage) ขึ้นสู่เครื่องแม่ข่ายเพื่อทดสอบใช้งานกลุ่มผู้ใช้ภายใน [Download](https://github.com/chingchai/landslides/releases/tag/v1.0) ซึ่งผู้ใช้งานสามารถเข้าทดสอบได้ที่ [Link](http://www3.cgistln.nu.ac.th/nanlandslide/map/#!/)

### Week 3: 17/07/2017 - 23/07/2017
* [ ] วิเคราะห์ลุ่มน้ำย่อย (sub-watershed) โดยมีเงื่อนไขว่าลุ่มย่อยน้ำจะต้องอยู่ในลุ่มน้ำสาขาของตนเองและขอบจะต้องไม่เกินลุ่มน้ำสาขา
* [ ] สร้างระบบหลังบ้าน (Backend) สำหรับการวิเคราะห์ข้อมูลพื้นที่เสี่ยงภัยดินถล่มในลุ่มน้ำน่านในเครื่องแม่ข่าย (Server side)
* [ ] เชื่อมต่อฐานข้อมูลเชิงพื้นที่ PotgreSQL/PostGIS ให้สามารถทำงานร่วมกับ GRASS GIS สำหรับใช้ในการวิเคราะห์เพื่อจะส่งข้อมูลหมู่บ้านที่เสียงดินถล่มสำหรับแสดงผลหน้าเว็บแผนที่
 