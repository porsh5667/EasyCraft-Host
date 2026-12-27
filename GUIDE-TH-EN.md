# EasyCraft Host 1.0.0 · คู่มือ / User guide

Created by **porsh5667** • Windows x64 • Java / Bedrock / Crossplay

## 1. เริ่มใช้งาน / Getting started

1. หยุดเซิร์ฟเวอร์ทุกตัวและปิด EasyCraft รุ่นเดิมก่อนอัปเดต สำรองโฟลเดอร์ `%LOCALAPPDATA%\EasyCraft` ทั้งหมดไว้ในที่อื่น
2. แตก ZIP รุ่นใหม่ทั้งหมดลงโฟลเดอร์ใหม่ จากนั้นเปิด EasyCraftHost.exe ไม่ต้องลง .NET เพิ่ม (รวม runtime ในชุด Windows x64) แต่ Java Server ต้องมี Java รุ่นที่ตรงกัน
3. หน้า Launchpad ให้เลือก Java Edition, Bedrock Edition หรือ Crossplay. เมนูด้านซ้ายเปิดระบบต่าง ๆ กดโลโก้เพื่อย่อ/ขยายเมนู เปลี่ยนภาษาไทย/อังกฤษจากแถบบน เลือก Settings → Appearance เพื่อเปลี่ยนธีม ปิดแอนิเมชันหรือ GIF ได้ตามต้องการ
4. ใช้โปรแกรมเป็นผู้ใช้ Windows ปกติ ทำเป็นเซิร์ฟเวอร์เฉพาะกลุ่มเพื่อนที่รู้จัก ไม่เปิดเผย IP สาธารณะโดยไม่จำเป็น

EN: Stop all servers, close the old app, back up the entire LocalAppData/EasyCraft folder, extract the full ZIP into a new folder and launch the EXE. The runtime is included. Choose an edition on Launchpad; the top bar selects language and Java profile. Existing settings are retained.

## 2. Java Edition
- Launchpad → Java → Create server. เลือก Survival/SMP/Creative/Hardcore, ชื่อ, loader, version, seed, โลกปกติหรือ Flat, RAM, จำนวนผู้เล่น, พอร์ต และ Java. อ่าน EULA ก่อนยอมรับ
- Vanilla คือแบบพื้นฐาน, Paper/Purpur รองรับปลั๊กอิน, Fabric รองรับม็อด Fabric. รุ่นที่แสดงมาจากแค็ตตาล็อกจริงในช่วง 1.6–26.4.1 และตัวเลือกขึ้นกับ loader. Core SMP มีเฉพาะ build ที่ระบุรองรับ
- Start → รอ Ready. Copy IP; เพื่อนใน LAN ใช้ IP เครื่องที่เปิดเซิร์ฟและพอร์ตที่กำหนด เลือก Local network เฉพาะเมื่อจำเป็น ใช้บัญชีที่ตรวจสอบได้ เปิด Whitelist หากต้องการจำกัดผู้เล่น
- Console: พิมพ์คำสั่งหนึ่งบรรทัด, ค้นข้อความ, หยุดเซิร์ฟก่อนแก้ไฟล์และโหลดม็อด อย่าปิด Java แบบบังคับ
- Players / ranks: พิมพ์ชื่อผู้เล่นหรือเลือกชื่อที่เคยเข้า เพิ่ม whitelist และตรวจรายการจริง จัดยศ Core ในหน้าเดียวกัน (ยศแสดงผลไม่เท่ากับ OP)
- Studio: เปิด/ปิด TAB, scoreboard, clan, health bar, คำสั่ง SMP และป้ายชื่อจาก Core. ไม่เพิ่มระบบเงิน
- Server settings: พอร์ต, RAM, slots, view/simulation, rules, world border. Home ≤20, Mid ≤100, Pro ≤1000 เป็นเพดานการตั้งค่า ไม่ใช่จำนวนที่เครื่องรองรับจริง

EN: Create a Java profile, select compatible loader/version/Java, accept EULA and start. Enter commands through Console. Use Players for whitelist/ranks and Studio for supported EasyCraft Core options. World settings and tier limits are under Server settings. Stop the server before changing content.

## 3. Mod Hub / Modrinth
- เลือกโปรไฟล์ Paper/Purpur หรือ Fabric ก่อน. Vanilla ไม่ใช้ plugin/mod JAR.
- Plugins/Mod Hub → ป้อนชื่อ เช่น Lithium (Fabric) หรือ LuckPerms (Paper) แล้ว Search. ผลค้นหากรองตาม loader, game version และ server support.
- เลือกรายการ → Install. ตัววางแผนเลือก Release ที่ตรง, หา required dependencies, แสดงรายการก่อนติดตั้ง ตรวจ SHA-512 และอ่าน metadata ของ JAR. ไม่รับประกันว่าทุกม็อดเข้ากันได้, ให้สำรองและตรวจ Console หลังเปิดใหม่
- CurseForge, Hangar, SpigotMC มีปุ่มเปิดเว็บไซต์; ดาวน์โหลด JAR ที่ตรงด้วยตนเองจากแหล่งที่เชื่อถือได้ แล้วกด Import JAR. ไม่ได้ใช้ API ติดตั้งอัตโนมัติของเว็บไซต์เหล่านี้
- Config editor ใช้ปรับไฟล์ที่รองรับ หยุดเซิร์ฟก่อนบันทึก. Disable/enable จากรายการติดตั้ง; ดู Backup ก่อนเปลี่ยนหลายรายการ
- ไม่มี Forge/NeoForge installer ในรุ่นนี้ และ Bedrock ไม่ใช้ Java JAR

EN: Select Paper/Purpur or Fabric. Search Modrinth, choose a result and review the dependency list. The downloader verifies SHA-512 and the JAR metadata. External provider buttons open their official sites; manually import matching JAR files. No Forge/NeoForge launcher or automatic third-party provider API installer in this build.

## 4. Bedrock Edition
1. Launchpad → Bedrock → Official download. ดาวน์โหลด Windows Bedrock Dedicated Server ZIP จาก Minecraft; อ่านเงื่อนไขที่เว็บไซต์
2. ใส่ชื่อ, พอร์ต IPv4 UDP (ค่าเริ่มต้น 19132), slots, ยอมรับเงื่อนไข, Choose ZIP and create. ต้องเป็น ZIP ที่มี bedrock_server.exe และ server.properties ที่ราก
3. เลือก Bedrock profile → Start. โปรแกรมเปิด native process แยกจาก Java; ไม่ต้องติดตั้ง Java สำหรับ Bedrock. ใช้ console ตรงหน้า Bedrock เพื่อส่งคำสั่ง
4. Settings: gamemode, view/tick distance, allowlist, Save เมื่อหยุด. ใช้ Add/Remove allowlist ด้วย Xbox gamertag ได้ทั้งตอนหยุดและตอนเปิด (ออนไลน์ส่งคำสั่งไปที่เซิร์ฟที่เลือก) หากเปิด allowlist ให้เพิ่มรายชื่อตัวเองด้วย
5. Snapshot: หยุดก่อนสำรองข้อมูล. Restore ZIP จะย้ายโฟลเดอร์เดิมเก็บไว้แล้วเปลี่ยนไปใช้ ZIP ที่เลือก. อย่าลบโฟลเดอร์ .before- จนตรวจโลกใหม่เสร็จ
6. Bedrock ใช้ authentication ออนไลน์และ UDP พอร์ตที่เลือก ส่วน IPv6 ใช้พอร์ตถัดไป. ตรวจ firewall และ Windows loopback ตามคู่มือ Microsoft. ไม่มีการแก้ firewall อัตโนมัติ. ตัวโปรแกรมเกมและเวอร์ชันมาจาก ZIP ที่ผู้ใช้เลือก ไม่มีตัวเลือกดาวน์โหลด BDS ทุกเวอร์ชันอัตโนมัติ
7. ข้อมูลอยู่ใน LocalAppData/EasyCraft/bedrock แยกจาก Java; เวอร์ชันเดิมไม่รู้จักโปรไฟล์ Bedrock. แนะนำไม่เปิด Java และ Bedrock พร้อมกันถ้า RAM น้อย

EN: Download the official Windows BDS ZIP, import it, select the profile and start. The Bedrock runtime is separate from Java. IPv4 uses the selected UDP port; IPv6 uses port + 1. Use Xbox gamertags for allowlist. Stop before settings and snapshots. No game binaries or automatic historical BDS downloads are bundled.

## 5. Crossplay
- สร้าง/เลือก Paper หรือ Purpur แบบ authenticated จากตัวเลือก Java แถบบน
- Crossplay → Install Geyser & Floodgate. โปรแกรมตรวจว่า Geyser build ทางการล่าสุดมี Minecraft รุ่นเดียวกับโปรไฟล์ใน Modrinth แล้วดาวน์โหลด JAR ที่ระบุ build จาก GeyserMC พร้อม SHA-256. ถ้ารุ่นไม่ตรง ระบบจะหยุดและบอกให้ใช้คู่มือทางการ; นำเข้า JAR ที่รองรับเองใน Mod Hub ได้
- เปิด Java ครั้งหนึ่งให้ Geyser สร้าง config.yml จากนั้นหยุด
- ตั้ง port ที่ไม่ซ้ำ Java, Bedrock และโปรแกรมอื่น เช่น Java TCP 25565 และ Geyser 19132 TCP/UDP. เลือก Floodgate ถ้าติดตั้งแล้ว. Save bridge settings. หาก Geyser รุ่นใหม่ใช้ config schema ที่เปลี่ยน โปรแกรมไม่เขียนทับ ให้ใช้คู่มือ.
- เปิด Java ใหม่ ตรวจ Console ว่า plugin โหลดสำเร็จ. Java client ต่อด้วย Java TCP, Bedrock client ต่อด้วยพอร์ต Geyser. รองรับเฉพาะ protocol ที่ Geyser ระบุในคู่มือ บางรุ่นต้องใช้ ViaVersion. ไม่ได้ผสาน Bedrock world เข้ากับ Java world
- ไม่ได้ทดสอบการเล่นด้วย Bedrock client จริงในสภาพแวดล้อมนี้

EN: Choose authenticated Paper/Purpur. Install the matched bridge builds, start and stop to generate configuration, configure the distinct bridge port and restart. Verify supported protocol versions and plugin logs. Older Java versions may require ViaVersion and manual compatible bridge installation.

## 6. เครื่องมือ 8 แบบ / Toolkit
| Tool | วิธีใช้ / Use |
|---|---|
| Mod Hub | Search/install compatible add-ons with explicit plan. |
| Compatibility Lab | ตรวจชื่อ JAR ซ้ำและไฟล์อ่านไม่ได้; ไม่รับรอง runtime compatibility. |
| World Vault | Import/export worlds and choose active world while stopped. |
| Smart Optimizer | คำนวณ RAM/View/Simulation จาก RAM ที่ระบบรายงาน, CPU threads, slots. Review and click Use recommendation; advisory only. |
| Server Pulse | ดู CPU/RAM peak และผู้เล่นสูงสุดจากข้อมูลจริงใน session; export stats ใน Dashboard. |
| Connection Doctor | ตรวจพอร์ตในเครื่องและ LAN IP; ไม่ได้ตรวจการเข้าจาก WAN. |
| Server Workshop | ส่งออก/นำเข้า JSON เฉพาะ resource settings และ rules; ไม่รวมโลก IP หรือรหัสผ่าน. |
| Crash Assistant | อ่าน log ใน Console, ตรวจข้อความปัญหา RAM, Java, port, dependency และ lag. แนะนำวิธีตรวจต่อ ไม่มีการแก้ไฟล์อัตโนมัติ. |

Guardian ยังมี Port Checker, Storage Analyzer, Duplicate add-ons, Backup Reader และ Server Doctor เดิม; Time Machine สำรอง/กู้คืน Java, ตรวจความเปลี่ยนแปลง region. Server archive/restore อยู่ใน Java Dashboard.

## 7. Troubleshooting
- Empty home: กด Java, Bedrock หรือ Crossplay เพื่อเริ่ม เลขรุ่น 1.0.0 อยู่ด้านล่างขวา
- ไม่พบ version: ดึงแค็ตตาล็อกใหม่ ตรวจเน็ตและ loader ที่เลือก
- เข้าไม่ได้: เช็กสถานะ Ready, version, whitelist/allowlist, IP และ port; ถ้า LAN ตรวจ firewall เอง หลีกเลี่ยงการปิดระบบความปลอดภัย
- Java error: ตรวจ Java ที่เลือกให้ตรง. Bedrock error: ตรวจว่า ZIP เป็น Windows x64 และติดตั้ง Visual C++ runtime ตามคู่มือ Microsoft ถ้าระบบแจ้งว่าขาด
- อย่ากู้คืน ZIP ขณะเซิร์ฟเปิด; เก็บข้อมูลสำรองภายนอก PC
- หาก UI มีปัญหา เก็บ screenshot หน้าจอจริงพร้อม Windows scale, ขนาดหน้าต่าง และธีมที่ใช้

## 8. Links
- Minecraft Bedrock Dedicated Server https://www.minecraft.net/en-us/download/server/bedrock
- Microsoft Bedrock guide https://learn.microsoft.com/en-us/minecraft/creator/documents/bedrockserver/getting-started
- Geyser setup https://geysermc.org/wiki/geyser/setup/
- Floodgate setup https://geysermc.org/wiki/floodgate/setup/
- Modrinth https://modrinth.com/
- Modrinth API https://docs.modrinth.com/api/operations/searchprojects/
- CurseForge https://www.curseforge.com/minecraft
- Hangar https://hangar.papermc.io/
- SpigotMC https://www.spigotmc.org/resources/
