# Thai-Ghost-Assets

โมเดล 3 ตัวสำหรับเกม Roblox

| โฟลเดอร์ | ตัวละคร | ชื่อเดิมในไฟล์ | กระดูก | ท่า |
|---|---|---|---|---|
| `PhiPong` | ผีโพง | B06 | 30 | Attack, BasicHit, Charge, Chase, Death, Idle, Jump, Run, Skill, Walk |
| `Dog` | หมา | Dog | 25 | Attack, Chase, Death, Idle |
| `Mask` | หน้ากาก | B444 | 6 | Attack, Chase, Death, Idle |

## เวอร์ชัน

- `v1-Original` ต้นฉบับจาก Tripo (GLB) และ Texture 4096x4096 (PNG) ยังไม่มี Rig
- `v2-Rig` ใส่ Rig แล้ว (FBX / GLB / BLEND)
- `v3-Animations` FBX แยกทีละท่า และไฟล์รวมทุกท่า `*Actions` (GLB / BLEND)
- `v4-Colors` เฉพาะผีโพง: สีดำและสีแดง พร้อม Rig และท่า

## การใช้งาน

ใช้ FBX ใน `v2-Rig` และ `v3-Animations` สำหรับ Roblox Studio (Texture ฝังอยู่ในไฟล์แล้ว)
GLB ใน `v1-Original` บีบอัดแบบ `EXT_meshopt_compression` บางโปรแกรมอาจเปิดไม่ได้

## ภาพตัวอย่าง

ภาพแยกทีละส่วนอยู่ในโฟลเดอร์ `Previews`

![ผีโพง](Previews/PhiPong.png)
![หมา](Previews/Dog.png)
![หน้ากาก](Previews/Mask.png)
