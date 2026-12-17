<div align="center">

# Jirawat Maklam

**Computer Science Student**

Data·Developer·AI·Cloud

Gmail: koonwat1524@gmail.com | IG: [jirawat1508](https://www.instagram.com/jirawat1508) | Phone: 063-746-4493

</div>

---

## About

นักศึกษาสาขาวิทยาการคอมพิวเตอร์ (คาดว่าจะสำเร็จการศึกษาปี 2027) กำลังมองหาโอกาสฝึกสหกิจศึกษาด้าน **Data / Developer / AI / Cloud** โดยมีความสนใจด้าน Data เป็นพิเศษ

มีประสบการณ์ทำงานกับข้อมูลจากธุรกิจจริง ตั้งแต่การวางแผนเก็บข้อมูล ทำความสะอาดข้อมูล เขียนสคริปต์อัตโนมัติแทนงาน manual ไปจนถึงการนำเสนอ Insight ด้วย Dashboard เพื่อให้เจ้าของกิจการใช้ตัดสินใจได้จริง ควบคู่กับพื้นฐานการพัฒนาระบบครบวงจร (Backend, Database, AI/RAG, Frontend) และการนำระบบขึ้นใช้งานจริงบน Cloud ด้วย Docker และบริการแบบ PaaS จากโปรเจกต์ที่ลงมือทำเองตั้งแต่ต้นจนจบ

<br/>

## Education

| | |
|---|---|
| **สถาบัน** | Rajamangala University of Technology Suvarnabhumi |
| **สาขา** | Bachelor of Science in Computer Science |
| **เกรดเฉลี่ย** | 3.80 / 4.00 |
| **คาดว่าจะจบ** | 2027 |

<br/>

## Tech Stack
 
| | |
|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-0F136E?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-0F136E?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-0F136E?style=flat-square&logo=javascript&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-0F136E?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-0F136E?style=flat-square&logo=css3&logoColor=white) |
| **Data & AI** | ![pandas](https://img.shields.io/badge/pandas-0F136E?style=flat-square&logo=pandas&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0F136E?style=flat-square&logo=postgresql&logoColor=white) ![Excel](https://img.shields.io/badge/Excel-0F136E?style=flat-square&logo=microsoft-excel&logoColor=white) ![Google Sheets](https://img.shields.io/badge/Google_Sheets-0F136E?style=flat-square&logo=google-sheets&logoColor=white) ![Looker Studio](https://img.shields.io/badge/Looker_Studio-0F136E?style=flat-square&logo=looker&logoColor=white) ![OpenAI API](https://img.shields.io/badge/OpenAI_API-0F136E?style=flat-square&logo=openai&logoColor=white) |
| **Frameworks & Libraries** | ![FastAPI](https://img.shields.io/badge/FastAPI-0F136E?style=flat-square&logo=fastapi&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-0F136E?style=flat-square&logo=flask&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-0F136E?style=flat-square&logo=node.js&logoColor=white) ![Express](https://img.shields.io/badge/Express-0F136E?style=flat-square&logo=express&logoColor=white) ![Chart.js](https://img.shields.io/badge/Chart.js-0F136E?style=flat-square&logo=chartdotjs&logoColor=white) |
| **Cloud & DevOps** | ![Docker](https://img.shields.io/badge/Docker-0F136E?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-0F136E?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-0F136E?style=flat-square&logo=github&logoColor=white) ![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-0F136E?style=flat-square&logo=cloudflare&logoColor=white) ![Render](https://img.shields.io/badge/Render-0F136E?style=flat-square&logo=render&logoColor=white) ![Neon](https://img.shields.io/badge/Neon-0F136E?style=flat-square&logo=neon&logoColor=white) |
 
<sub>Currently exploring: Cloud Computing, Virtual Machine</sub>
 
<br/>

## Flagship Project

<table>
<tr>
<td width="55%" valign="top">

### Smart Rights Viewer
**AI Government Benefits Checker**

ระบบตรวจสอบสิทธิประโยชน์ภาครัฐเบื้องต้นจากข้อความภาษาไทยแบบอิสระ ผู้ใช้พิมพ์เล่าสถานการณ์ของตนเอง (อายุ, สถานะงาน, ประกันสังคม, รายได้, สัญชาติ) ระบบค้นหลักฐานจากคลังความรู้ด้วย **RAG** แล้วให้ **LLM** ตัดสินว่าเข้าเกณฑ์สิทธิใดบ้าง

- แบ่งผลเป็น 3 สถานะ พร้อมเหตุผลและแหล่งอ้างอิง
- ตรวจสอบแหล่งอ้างอิงที่ LLM ตอบกลับกับหลักฐานจริง และตัดผลที่ไม่มีหลักฐานรองรับ
- AI Input Assistant แนะนำข้อมูลที่ควรเพิ่มระหว่างพิมพ์ และแดชบอร์ดสถิติการใช้งาน
- จำกัดอัตราการเรียกใช้ (rate limiting) และทำ caching ฝั่ง Backend
- นำขึ้นใช้งานจริงบน Cloud พร้อม auto-deploy จาก GitHub

**Backend** `Python` `FastAPI` `SQLAlchemy (async)` `PostgreSQL`
**AI** `OpenAI LLM` `Embeddings (RAG)`
**Frontend** `HTML` `CSS` `JavaScript` `Chart.js`
**Deployment** `Docker` `Cloudflare Pages` `Render` `Neon`

```text
Cloudflare Pages (Frontend) → Render + Docker (FastAPI) → Neon (PostgreSQL) + OpenAI API
```

**[Smart Rights Viewer](https://smart-rights-viewer.pages.dev)** · **[Repository](https://github.com/Jirawattttt/RAG_AI_TEXT)**

<sub>หมายเหตุ: Backend ใช้แผนฟรี หากไม่มีผู้ใช้งานระยะหนึ่ง การเปิดใช้งานครั้งแรกอาจใช้เวลาประมาณ 1 นาที</sub>

</td>
<td width="45%" valign="top">

<img src="https://raw.githubusercontent.com/Jirawatttt/RAG_AI_TEXT/main/assets/Result0.png" width="100%" alt="Smart Rights Viewer - Result Page" />

</td>
</tr>
</table>

<br/>

## Featured Projects

### Data

<table>
<tr>
<td width="50%" valign="top">

**Data & Insight Analyst** — ร้านเครื่องดื่มและอาหาร

เขียนสคริปต์ Python แทนขั้นตอนทำรายงานยอดขายที่เดิมทำมือทุกเดือน: รวมไฟล์ export จาก POS หลายไฟล์, ทำความสะอาดและจับคู่ชื่อสินค้ากับ master menu อัตโนมัติ, สรุปยอดขายและกำไรตามวันในสัปดาห์, แยกยอดตามหมวดหมู่ พร้อม cross-check กับใบเสร็จ ลดเวลาทำรายงานจากหลักชั่วโมงเหลือเพียงรันคำสั่งเดียว

`Python` `pandas` `openpyxl` `Google Sheets` `Excel`

**[Repository](https://github.com/Jirawattttt/Data_Script)**

</td>
<td width="50%" valign="top">

**Data Assistant** — ผู้รับเหมาก่อสร้าง

รวบรวมข้อมูลค่าใช้จ่ายจากใบเสร็จ ทำความสะอาดข้อมูล และสรุปภาพรวมค่าใช้จ่ายของโปรเจกต์ตามประเด็นที่ผู้รับเหมาต้องการทราบ ใช้ประกอบการควบคุมงบประมาณจริงหน้างาน

`Google Sheets`

</td>
</tr>
</table>

### Developer / Learning

<table>
<tr>
<td width="100%" valign="top">

**My-Learning** — รวมโปรเจกต์ฝึกพัฒนาซอฟต์แวร์

โปรเจกต์ที่ลงมือทำจริงตั้งแต่ต้นจนจบ แต่ละโปรเจกต์เชื่อมต่อฐานข้อมูลจริงและมี README อธิบายหลักการทำงานของตัวเอง

- **Weather API Web** — เว็บเช็คสภาพอากาศแบบเรียลไทม์ ผ่าน REST API ของตัวเอง · `Node.js` `Express` `Open-Meteo API`
- **Product CRUD Web** — ระบบจัดการสินค้า เพิ่ม/ดู/ลบ เชื่อมต่อฐานข้อมูลจริง · `Python` `Flask` `PostgreSQL`
- **Login & Register** — ระบบสมัครสมาชิกและเข้าสู่ระบบ เข้ารหัสผ่านด้วย bcrypt · `Node.js` `Express` `PostgreSQL` `bcrypt`

`JavaScript` `Python` `HTML` `CSS`

**[Repository](https://github.com/Jirawattttt/My_Learning)**

</td>
</tr>
</table>

<br/>

<div align="center">

เปิดรับโอกาสฝึกสหกิจศึกษา · ติดต่อได้ตามช่องทางด้านบน

</div>
