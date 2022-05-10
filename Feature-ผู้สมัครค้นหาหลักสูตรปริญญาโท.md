# Flow ผู้สมัครค้นหาหลักสูตรปริญญาโท

* [**User Flow**](#User-Flow)
* [**UI Flow**](#UI-Flow)
* [**Acceptance Test**](#Acceptance-Test)
* [**Technical**](#Technical)
* [**Testing**](#Testing)

## Project Management Tools
> [**https://app.asana.com/0/1202251930812210/board**](https://app.asana.com/0/1202251930812210/board)

## User Flow
1. เมื่อผู้ใช้งาน เข้าสู่ Flow นี้จะมาอยู่ที่หน้า `Master Explore Page` หรือ หน้าค้นหาหลักสูตรปริญญาโท


## UI Flow
### Master Explore Page (หน้าค้นหาหลักสูตรปริญญาโท)
* เมื่อผู้ใช้งาน เข้าสู่ Flow นี้ จะมาอยู่ที่หน้า `Master Explore Page` หรือ หน้าค้นหาหลักสูตรปริญญาโท โดยจะพบกับ Search Box ที่สามารถค้นหาหลักสูตรตาม Filter ต่าง ๆ ได้แก่ คณะ, รอบรับสมัคร, โครงการ, หลักสูตร ไทย / นานาชาติ
* เมื่อผู้ใช้งานเลือก Filter ต่าง ๆ ระบบจะทำการค้นหาประกาศรับสมัครให้ตาม Filter ที่ผู้ใช้งานเลือกโดยอัตโนมัติ
* ผลการค้นหาในแต่ละ Card จะมีรายละเอียดการรับสมัคร รวมถึงปุ่มต่าง ๆ ได้แก่ ปุ่มสำหรับสมัครในหลักสูตรนั้น ๆ,  ปุ่มสำหรับดูประกาศรับสมัคร, ปุ่มสำหรับดูคุณสมบัติผู้สมัคร

## Acceptance Test
> [**https://docs.google.com/spreadsheets/d/10rqy3NIe-QZU_EtmhxkySx5QYPklzE0-2SjIylkKyJ0/edit?usp=sharing**](https://docs.google.com/spreadsheets/d/10rqy3NIe-QZU_EtmhxkySx5QYPklzE0-2SjIylkKyJ0/edit?usp=sharing)

## Technical
### Frontend
* UI Design
* Coding - Nuxt.js
* Testing - Jest
* Deployment - Docker

### Backend
* API Design
* Coding - Node.js
* Testing - Mocha, Supertest
* Deployment - Docker

### Database
* MongoDB
> แอปพลิเคชัน Admission เลือกใช้ MondoDB เป็น Database ซึ่งมีภาพรวม Database Collection ดังนี้
> * Faculty (คณะ)
> * ApplicationRound (รอบการสมัคร)
> * Program (โครงการ)
> * Syllabus (หลักสูตร)
> * Annoucement (ประกาศรับสมัคร)

## Testing
### Frontend
* Testing - Jest
> * Unit Testing ทดสอบการทำงานในส่วนเล็ก ๆ เช่น การทดสอบแสดงผล Component ต่าง ๆ ภายในหน้าเว็บ
> * Component Testing ทดสอบการทำงานในส่วนที่เป็นรอยต่อ โดยมีการ Render หน้าเว็บและเรียก API โดยใช้ Mockup API

### Backend
* Testing - Mocha, Supertest
> * Unit Testing ทดสอบการทำงานในส่วนเล็ก ๆ เช่น การทดสอบการดึงข้อมูลจาก Mockup Database
> * Component Testing ทดสอบการทำงานในส่วนที่เป็นรอยต่อ โดยมีการเรียก API ด้วย Supertest และดึงข้อมูลจาก Mockup Database

## Run My Project

### Frontend
```
git clone https://github.com/taritinth/swdev-final.git

cd frontend

npm run dev
```
### Backend
```
git clone https://github.com/taritinth/swdev-final.git

cd backend

npm run dev
```

***

[**Back to top**](#Flow-ผู้สมัครค้นหาหลักสูตรปริญญาโท)