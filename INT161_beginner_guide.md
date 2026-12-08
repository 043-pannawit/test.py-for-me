# INT161 คู่มือฉบับมือใหม่: Express + Prisma + Zod (อธิบายตั้งแต่ศูนย์)

> ไฟล์นี้เขียนสำหรับคนที่ **ยังไม่เข้าใจอะไรเลย** อ่านเรียงจากบนลงล่างได้เลย
> แต่ละส่วนจะอธิบายว่า "มันคืออะไร" → "ใช้ทำไม" → "เขียนยังไง" → "พลาดตรงไหนบ่อย"
> **วิธีใช้ในห้องสอบ:** เปิดไฟล์นี้ข้าง ๆ แล้วพิมพ์โค้ดเอง อย่า copy ทั้งก้อน (มี Engine ตรวจ) และยึด spec ของข้อสอบเป็นหลักเสมอ

---

## สารบัญ

1. ภาพรวม: เรากำลังสร้างอะไร
2. พื้นฐาน JavaScript ที่ต้องรู้ (async/await, destructuring ฯลฯ)
3. Express คืออะไร: request / response / route / middleware
4. ฐานข้อมูลกับ Prisma คืออะไร
5. อ่าน `schema.prisma` ให้ออก (model, relation)
6. คำสั่ง Prisma ที่ใช้อ่าน/เขียนข้อมูล (CRUD)
7. Pagination (แบ่งหน้า)
8. Filtering และ Sorting (กรอง/เรียง)
9. Relations (ข้อมูลที่เชื่อมกัน) ใน Prisma
10. Zod: ตรวจข้อมูลที่ส่งเข้ามา
11. Error Handler ส่วนกลาง
12. ประกอบทุกอย่างเป็นโปรเจกต์เล็ก ๆ ทีละขั้น
13. วิธีทำข้อสอบจริง (ขั้นตอนตั้งแต่เปิดโจทย์)
14. อ่าน error ให้เป็น + ตารางแก้ปัญหา
15. พจนานุกรมศัพท์
16. แบบฝึกหัดสำหรับซ้อม

---

## 1. ภาพรวม: เรากำลังสร้างอะไร

เรากำลังสร้าง **API (เว็บเซิร์ฟเวอร์ที่ตอบเป็น JSON)** ลองนึกภาพร้านอาหาร:

```
ลูกค้า (Client)  --สั่งอาหาร-->  พนักงาน (Express)  --ไปถามครัว-->  ครัว/ตู้เก็บของ (Database)
                 <--ส่งอาหาร--                       <--เอาของมา--
```

- **Client** = คนหรือโปรแกรมที่ส่งคำขอมา (ในข้อสอบคือ test อัตโนมัติ)
- **Express** = ตัวรับคำขอ แล้วตอบกลับ
- **Prisma** = ตัวช่วยคุยกับฐานข้อมูล (เหมือนล่ามแปลภาษา JavaScript → SQL)
- **Zod** = ยามหน้าประตู ตรวจว่าข้อมูลที่ส่งมาถูกรูปแบบไหม ถ้าไม่ถูกก็ไม่ให้ผ่าน
- **Error Handler** = จุดรวมจัดการเมื่อมีอะไรผิดพลาด ให้ตอบกลับเป็นแบบเดียวกันหมด

**ข้อสอบจะให้ทำอะไร:** ทำ endpoint (ช่องทางรับคำขอ) หลายอัน เช่น "ดูรายการสินค้าแบบแบ่งหน้า", "เพิ่มสินค้า", "ลบสินค้า" โดย
- ข้อมูลที่ส่งมาต้องถูกตรวจด้วย Zod
- ดึง/บันทึกข้อมูลด้วย Prisma
- ถ้าผิดพลาดต้องตอบ status code ที่ถูก (เช่น 400, 404)

---

## 2. พื้นฐาน JavaScript ที่ต้องรู้

### 2.1 ตัวแปรและ object

```js
const name = 'Somchai'          // const = ตัวแปรที่ไม่ถูกกำหนดค่าใหม่
let count = 0                   // let = ตัวแปรที่เปลี่ยนค่าได้

const product = { id: 1, name: 'Phone', price: 15000 }   // object
console.log(product.name)       // 'Phone'
console.log(product['price'])   // 15000

const list = [1, 2, 3]          // array
console.log(list[0])            // 1
console.log(list.length)        // 3
```

### 2.2 Destructuring (แกะค่าออกมาจาก object/array)

```js
const product = { id: 1, name: 'Phone', price: 15000 }

const { name, price } = product      // ได้ name = 'Phone', price = 15000
const { id: productId } = product    // เปลี่ยนชื่อ: productId = 1

const [first, second] = [10, 20]     // first = 10, second = 20
```

ในโค้ด Express จะเจอบ่อยมาก เช่น `const { page, pageSize } = req.query`

### 2.3 Spread `...` (กระจาย/รวม object)

```js
const a = { x: 1, y: 2 }
const b = { ...a, z: 3 }       // { x: 1, y: 2, z: 3 }
const c = { ...a, x: 99 }      // { x: 99, y: 2 }  (ตัวหลังทับตัวแรก)
```

### 2.4 Arrow function

```js
const add = (a, b) => a + b
const add2 = (a, b) => {
  return a + b
}
```

### 2.5 async / await (สำคัญมาก)

การคุยกับฐานข้อมูลต้อง **รอ** ผลลัพธ์ จึงเป็น "asynchronous"

```js
// ❌ ไม่ใส่ await: ได้ Promise (ของที่ยังไม่เสร็จ) ไม่ใช่ข้อมูลจริง
const products = prisma.product.findMany()

// ✅ ใส่ await: รอให้เสร็จก่อน แล้วค่อยได้ข้อมูล
const products = await prisma.product.findMany()
```

กฎ 2 ข้อ:
1. จะใช้ `await` ได้ ต้องอยู่ในฟังก์ชันที่ประกาศ `async`
2. ถ้าลืม `await` มักได้ผลแปลก ๆ เช่น response เป็น `{}` ว่าง

```js
app.get('/products', async (req, res) => {      // <- มี async
  const products = await prisma.product.findMany()   // <- มี await
  res.json(products)
})
```

### 2.4 try / catch (ดักจับ error)

```js
try {
  // โค้ดที่อาจพัง
  const p = await prisma.product.findMany()
} catch (err) {
  // ถ้าพัง จะมาที่นี่ err คือก้อนข้อมูลบอกว่าพังเพราะอะไร
  console.log(err.message)
}
```

### 2.5 `throw` (โยน error เอง)

```js
if (!product) {
  throw new Error('Product not found')
}
```

### 2.6 Optional chaining และ `??`

```js
const city = user?.address?.city      // ถ้า user หรือ address เป็น undefined จะได้ undefined ไม่พัง
const size = query.size ?? 10         // ถ้า query.size เป็น undefined/null ใช้ 10
```

### 2.7 `import` / `export` (ES Modules)

```js
// ไฟล์ prisma.js
export const prisma = new PrismaClient()

// ไฟล์อื่น
import { prisma } from './prisma.js'    // ต้องใส่ .js ท้ายชื่อไฟล์เมื่อ import ไฟล์ของเราเอง
```

> ดู `package.json` ว่ามี `"type": "module"` ไหม ถ้ามี = ใช้ `import/export` ถ้าไม่มี = ใช้ `require/module.exports`
> **ให้เขียนสไตล์เดียวกับที่ template ใช้**

---

## 3. Express คืออะไร

### 3.1 โครงเล็กที่สุด

```js
import express from 'express'

const app = express()

app.use(express.json())          // ให้ Express อ่าน body แบบ JSON ได้ (ห้ามลืม!)

app.get('/hello', (req, res) => {
  res.json({ message: 'hello' })
})

app.listen(3000, () => {
  console.log('Server running on port 3000')
})
```

รัน server แล้วเปิด `http://localhost:3000/hello` จะเห็น `{"message":"hello"}`

### 3.2 Request / Response

- `req` (request) = สิ่งที่ลูกค้าส่งมา
- `res` (response) = สิ่งที่เราจะตอบกลับ

| ต้องการ | เขียน | ตัวอย่าง URL / การส่ง |
|---|---|---|
| ค่าใน path | `req.params.id` | `GET /products/5` → `id = '5'` |
| ค่าหลัง `?` | `req.query.page` | `GET /products?page=2&q=abc` |
| ข้อมูลใน body | `req.body.name` | POST ส่ง JSON `{ "name": "A" }` |

> ⚠️ `params` และ `query` **เป็น string เสมอ** (`'5'` ไม่ใช่ `5`) จึงต้องแปลงเป็นตัวเลข (ใช้ Zod `z.coerce.number()` ได้)

ตอบกลับ:

```js
res.json({ a: 1 })                    // ตอบ JSON (status 200)
res.status(201).json({ id: 1 })       // ตอบ JSON พร้อมกำหนด status
res.status(204).send()                // ตอบไม่มี body
res.status(404).json({ message: 'Not found' })
```

### 3.3 HTTP Method (ชนิดคำขอ) → ใช้ทำอะไร

| Method | ความหมาย | ตัวอย่าง |
|---|---|---|
| GET | ขอดูข้อมูล | `GET /products`, `GET /products/5` |
| POST | สร้างข้อมูลใหม่ | `POST /products` |
| PUT | แก้ทั้งชุด | `PUT /products/5` |
| PATCH | แก้บางส่วน | `PATCH /products/5` |
| DELETE | ลบ | `DELETE /products/5` |

### 3.4 Status code ที่ต้องรู้

| Code | ความหมาย | ใช้เมื่อ |
|---|---|---|
| 200 | OK | ดึง/แก้ข้อมูลสำเร็จ |
| 201 | Created | สร้างข้อมูลใหม่สำเร็จ |
| 204 | No Content | ลบสำเร็จ ไม่มีอะไรตอบกลับ |
| 400 | Bad Request | ข้อมูลที่ส่งมาไม่ถูกต้อง |
| 404 | Not Found | ไม่พบข้อมูล / ไม่มี route นั้น |
| 409 | Conflict | ข้อมูลซ้ำ (เช่น ชื่อที่ต้อง unique ซ้ำ) |
| 500 | Server Error | เซิร์ฟเวอร์พังโดยไม่คาดคิด |

### 3.5 Router (แยกไฟล์ route)

```js
// routes/products.js
import { Router } from 'express'
const router = Router()

router.get('/', async (req, res) => { /* ... */ })       // GET /products
router.get('/:id', async (req, res) => { /* ... */ })    // GET /products/5
router.post('/', async (req, res) => { /* ... */ })      // POST /products

export default router
```

```js
// app.js
import productRouter from './routes/products.js'
app.use('/products', productRouter)       // ทุก route ในไฟล์นั้นจะขึ้นต้นด้วย /products
```

`:id` คือ "ตัวแปรใน URL" เรียกว่า route parameter อ่านได้ที่ `req.params.id`

### 3.6 Middleware คืออะไร

Middleware = ฟังก์ชันที่ "ดักกลางทาง" ระหว่างรับ request กับตอบ response
มี 3 parameter: `(req, res, next)` เรียก `next()` เพื่อส่งต่อให้ตัวถัดไป

```js
const logger = (req, res, next) => {
  console.log(req.method, req.url)
  next()                  // ส่งต่อ ถ้าไม่เรียก request จะค้าง
}
app.use(logger)
```

ลำดับการวางสำคัญมาก Express ทำงาน **จากบนลงล่าง**:

```
express.json()  →  routes  →  404 handler  →  error handler
```

### 3.7 Error middleware มี 4 parameter

```js
app.use((err, req, res, next) => {
  res.status(500).json({ message: 'Something wrong' })
})
```

ต้องมี **ครบ 4 ตัว** แม้ไม่ได้ใช้ `next` ไม่งั้น Express ไม่ถือว่าเป็น error handler

### 3.8 ส่ง error ไปหา error handler

```js
router.get('/', async (req, res, next) => {
  try {
    // ...
  } catch (err) {
    next(err)             // โยน err ไปให้ error handler ส่วนกลาง
  }
})
```

- **Express 4:** ถ้าไม่ `try/catch` + `next(err)` โปรแกรมจะค้างหรือพัง
- **Express 5:** async function ที่ throw error จะถูกส่งเข้า error handler ให้อัตโนมัติ
- เช็กเวอร์ชันด้วย `npm ls express` ถ้าไม่แน่ใจ **ใส่ try/catch ไว้ก็ปลอดภัยทั้งสองเวอร์ชัน**

---

## 4. ฐานข้อมูลกับ Prisma

### 4.1 ฐานข้อมูล

เก็บข้อมูลเป็น **ตาราง (table)** เหมือน Excel:

**ตาราง `Category`**

| id | name |
|---|---|
| 1 | Phone |
| 2 | Laptop |

**ตาราง `Product`**

| id | name | price | categoryId |
|---|---|---|---|
| 1 | iPhone | 30000 | 1 |
| 2 | Galaxy | 25000 | 1 |
| 3 | MacBook | 50000 | 2 |

- **แถว (row)** = ข้อมูล 1 รายการ
- **คอลัมน์ (column / field)** = คุณสมบัติ
- **Primary Key (`id`)** = เลขประจำตัวแถว ไม่ซ้ำกัน
- **Foreign Key (`categoryId`)** = ตัวเลขที่ชี้ไปหาแถวในอีกตาราง (บอกว่า iPhone อยู่หมวด Phone)

### 4.2 Prisma คืออะไร

Prisma ให้เราเขียน JavaScript แทน SQL:

```js
// SQL:  SELECT * FROM Product WHERE price > 20000;
await prisma.product.findMany({ where: { price: { gt: 20000 } } })
```

ส่วนประกอบ:
- `schema.prisma` = ไฟล์ที่บอกว่ามีตารางอะไร คอลัมน์อะไรบ้าง
- **Prisma Client** = ตัวที่เราใช้เขียนโค้ด (`prisma.product.findMany()`) สร้างจาก schema ด้วย `npx prisma generate`
- **Adapter** = ตัวเชื่อมต่อกับฐานข้อมูลจริง (ในข้อสอบ template ตั้งไว้ให้แล้ว)

### 4.3 ไฟล์ตั้งค่าที่ต้องรู้

**`.env`** เก็บข้อมูลเชื่อมต่อ DB (เช่น host, user, password, ชื่อ DB) ต้องชี้ไปที่ `int161_exam_db`

**ไฟล์ที่สร้าง PrismaClient** (template แจกให้) หน้าตาประมาณนี้ ดูแล้วเข้าใจก็พอ **ใช้ของที่แจกมา อย่าเขียนใหม่**

```js
import { PrismaClient } from '@prisma/client'
// + adapter ของ MySQL ตามที่ template ตั้งไว้

export const prisma = new PrismaClient({ adapter })
```

จากนั้นไฟล์ไหนอยากใช้ DB ก็ `import { prisma } from '...'`

### 4.4 คำสั่งในเทอร์มินัล

```bash
npm install                # ติดตั้ง package ทั้งหมดตาม package.json (ทำครั้งแรกตอนเริ่มสอบ)
npx prisma generate        # สร้าง Prisma Client ใหม่ (ต้องทำทุกครั้งที่ schema เปลี่ยน)
npx prisma db pull         # อ่านโครงสร้าง DB ที่มีอยู่แล้ว มาเขียนลง schema.prisma
npx prisma studio          # เปิดหน้าเว็บดู/แก้ข้อมูลในตาราง (ช่วยดูว่าข้อมูลในตารางหน้าตาเป็นยังไง)
npm run dev                # รัน server (ดูชื่อ script ใน package.json)
npm test                   # รัน test (ดูชื่อ script ใน package.json)
```

---

## 5. อ่าน `schema.prisma` ให้ออก

```prisma
model Category {
  id       Int       @id @default(autoincrement())
  name     String    @unique
  products Product[]
}

model Product {
  id          Int      @id @default(autoincrement())
  name        String
  price       Decimal  @db.Decimal(10, 2)
  description String?
  categoryId  Int
  category    Category @relation(fields: [categoryId], references: [id])
}
```

อ่านทีละบรรทัด:

| โค้ด | ความหมาย |
|---|---|
| `model Product { ... }` | ตารางชื่อ `Product` |
| `id Int` | คอลัมน์ `id` เป็นจำนวนเต็ม |
| `@id` | เป็น primary key |
| `@default(autoincrement())` | รันเลขให้เองอัตโนมัติ (1, 2, 3...) |
| `String` | ข้อความ |
| `String?` | ข้อความ **ที่เป็นค่าว่าง (null) ได้** (เครื่องหมาย `?`) |
| `@unique` | ห้ามซ้ำกัน |
| `Decimal` | ทศนิยมแบบเงิน |
| `DateTime` | วันเวลา |
| `Boolean` | true/false |

### 5.1 Relation: One-to-Many (1 ต่อ หลาย)

"1 หมวดหมู่ มีสินค้าได้หลายชิ้น / 1 สินค้า อยู่ได้หมวดเดียว"

```prisma
model Category {
  products Product[]          // ฝั่ง "หนึ่ง": ถือรายการของฝั่ง "หลาย" (ไม่ใช่คอลัมน์จริงใน DB)
}

model Product {
  categoryId Int              // คอลัมน์จริงใน DB (foreign key)
  category   Category @relation(fields: [categoryId], references: [id])
}
```

จำให้ได้ว่า:
- `categoryId` = คอลัมน์จริงที่เก็บเลข
- `category` = "ทางลัด" ที่ Prisma ใช้ดึงข้อมูลหมวดหมู่ทั้งก้อน (ไม่มีคอลัมน์นี้ในตารางจริง)
- `products Product[]` = ทางลัดที่ใช้ดึงสินค้าทั้งหมดของหมวดนั้น

### 5.2 Many-to-Many (หลาย ต่อ หลาย)

ตัวอย่าง "นักศึกษา 1 คนลงได้หลายวิชา / 1 วิชามีนักศึกษาหลายคน" ต้องมีตารางกลาง

```prisma
model Student {
  id      Int      @id @default(autoincrement())
  courses Course[]
}
model Course {
  id       Int       @id @default(autoincrement())
  students Student[]
}
```

ถ้าตารางกลางมีข้อมูลเพิ่ม (เช่น เกรด) ต้องสร้างเป็น model เอง:

```prisma
model Enrollment {
  studentId Int
  courseId  Int
  grade     String?
  student   Student @relation(fields: [studentId], references: [id])
  course    Course  @relation(fields: [courseId], references: [id])
  @@id([studentId, courseId])      // primary key แบบรวมสองคอลัมน์
}
```

### 5.3 ถ้า schema ว่าง/ไม่ตรง DB

```bash
npx prisma db pull       # ดึงโครงสร้างจาก DB จริงมาเขียนลง schema
npx prisma generate      # แล้วสร้าง client ใหม่
```

> Prisma อาจตั้งชื่อ model/field ตามชื่อตารางใน DB (เช่น `product`, `categories`) ให้ดูชื่อจาก `schema.prisma` แล้วใช้ให้ตรง เช่น model ชื่อ `product` → `prisma.product`

---

## 6. Prisma CRUD (สร้าง / อ่าน / แก้ / ลบ)

CRUD = Create, Read, Update, Delete

### 6.1 อ่านทั้งหมด

```js
const products = await prisma.product.findMany()
// ได้ array: [ {id:1,...}, {id:2,...} ]
```

### 6.2 อ่านรายการเดียว

```js
const product = await prisma.product.findUnique({ where: { id: 5 } })
// เจอ -> object   ไม่เจอ -> null (ไม่ error)
```

`findUnique` ใช้ได้เฉพาะ field ที่เป็น `@id` หรือ `@unique` ถ้าอยากหาด้วย field อื่นใช้ `findFirst`

**ตรวจเสมอว่าเป็น null ไหม:**

```js
if (!product) {
  return res.status(404).json({ message: 'Product not found' })
}
```

### 6.3 สร้าง

```js
const created = await prisma.product.create({
  data: { name: 'iPhone', price: 30000, categoryId: 1 },
})
res.status(201).json(created)
```

### 6.4 แก้ไข

```js
const updated = await prisma.product.update({
  where: { id: 5 },
  data: { price: 28000 },        // ใส่เฉพาะ field ที่ต้องการแก้
})
```

ถ้า `id: 5` ไม่มีอยู่จริง Prisma จะ **throw error รหัส `P2025`** (ไม่ใช่คืน null) → ให้ error handler แปลงเป็น 404

### 6.5 ลบ

```js
await prisma.product.delete({ where: { id: 5 } })
// ไม่เจอ -> throw P2025 เช่นกัน
```

### 6.6 นับจำนวน

```js
const total = await prisma.product.count()
const totalExpensive = await prisma.product.count({ where: { price: { gt: 20000 } } })
```

### 6.7 ตารางสรุป: ไม่เจอข้อมูลแล้วเกิดอะไร

| คำสั่ง | ถ้าไม่เจอ |
|---|---|
| `findUnique` / `findFirst` | คืน `null` (ต้องเช็กเอง แล้วตอบ 404) |
| `findMany` | คืน `[]` (array ว่าง) |
| `update` / `delete` | **throw error P2025** |
| `findUniqueOrThrow` | throw error P2025 |

---

## 7. Pagination (แบ่งหน้า)

### 7.1 ทำไมต้องแบ่งหน้า

ถ้ามีสินค้า 10,000 ชิ้น จะไม่ส่งทั้งหมดในครั้งเดียว ให้ส่งทีละ "หน้า" เช่น หน้าละ 10 ชิ้น

### 7.2 แนวคิด: `skip` และ `take`

- `take` = ต้องการกี่รายการ (= pageSize)
- `skip` = ข้ามไปกี่รายการแรก

สมมติหน้าละ 10 รายการ (pageSize = 10):

| page | ต้องการรายการที่ | skip | take |
|---|---|---|---|
| 1 | 1–10 | 0 | 10 |
| 2 | 11–20 | 10 | 10 |
| 3 | 21–30 | 20 | 10 |

**สูตร:** `skip = (page - 1) * pageSize`

### 7.3 `totalPages` (จำนวนหน้าทั้งหมด)

```
totalPages = Math.ceil(total / pageSize)
```

ตัวอย่าง: มี 25 รายการ หน้าละ 10 → `Math.ceil(25/10)` = `Math.ceil(2.5)` = **3 หน้า**

### 7.4 ตัวอย่างเต็ม

```js
router.get('/', async (req, res, next) => {
  try {
    const page = Number(req.query.page) || 1
    const pageSize = Number(req.query.pageSize) || 10

    const [items, total] = await prisma.$transaction([
      prisma.product.findMany({
        skip: (page - 1) * pageSize,
        take: pageSize,
        orderBy: { id: 'asc' },       // ควรเรียงเสมอ ไม่งั้นลำดับอาจไม่คงที่
      }),
      prisma.product.count(),
    ])

    res.json({
      data: items,
      page,
      pageSize,
      total,
      totalPages: Math.ceil(total / pageSize),
    })
  } catch (err) {
    next(err)
  }
})
```

อธิบาย `prisma.$transaction([ A, B ])`: สั่งทำ A กับ B พร้อมกัน แล้วได้ผลเป็น array `[ผลA, ผลB]` เราจึงแกะได้ด้วย `const [items, total] = ...`

> ⚠️ **ชื่อ field ใน response (`data`, `total`, `totalPages` ฯลฯ) ต้องตรงตาม spec ข้อสอบเป๊ะ ๆ** ถ้า spec บอกว่าใช้ `items` ก็ต้องใช้ `items`
> ⚠️ ถ้ามีเงื่อนไขกรอง (`where`) ต้องใส่ `where` เดียวกันทั้งใน `findMany` และ `count` ไม่งั้น `total` จะผิด

### 7.5 ค่า default และขอบเขต

ถ้า client ไม่ส่ง `page` มา ควรใช้ 1 ถ้าส่งมาเป็น `0`, `-5`, `abc` ควรตอบ 400 (ให้ Zod จัดการ ดูหัวข้อ 10)

---

## 8. Filtering และ Sorting

### 8.1 `where` พื้นฐาน

```js
// สินค้าที่ categoryId = 1
await prisma.product.findMany({ where: { categoryId: 1 } })

// ชื่อมีคำว่า "phone"
await prisma.product.findMany({ where: { name: { contains: 'phone' } } })

// ราคา 1000–5000
await prisma.product.findMany({ where: { price: { gte: 1000, lte: 5000 } } })
```

### 8.2 ตัวดำเนินการเปรียบเทียบ

| อยากได้ | เขียน |
|---|---|
| เท่ากับ | `{ price: 100 }` หรือ `{ price: { equals: 100 } }` |
| ไม่เท่ากับ | `{ price: { not: 100 } }` |
| มากกว่า | `{ price: { gt: 100 } }` |
| มากกว่าหรือเท่ากับ | `{ price: { gte: 100 } }` |
| น้อยกว่า | `{ price: { lt: 100 } }` |
| น้อยกว่าหรือเท่ากับ | `{ price: { lte: 100 } }` |
| มีคำนี้อยู่ข้างใน | `{ name: { contains: 'ab' } }` |
| ขึ้นต้นด้วย | `{ name: { startsWith: 'ab' } }` |
| ลงท้ายด้วย | `{ name: { endsWith: 'ab' } }` |
| อยู่ในรายการ | `{ id: { in: [1, 2, 3] } }` |
| เป็นค่าว่าง | `{ description: null }` |
| ไม่เป็นค่าว่าง | `{ description: { not: null } }` |

> บน MySQL `contains` ปกติไม่สนตัวพิมพ์เล็ก/ใหญ่อยู่แล้ว **ไม่ต้องใส่ `mode: 'insensitive'`** (ใส่แล้วอาจ error)

### 8.3 AND / OR / NOT

```js
// AND: ใส่หลาย field ใน object เดียวกัน = ต้องตรงทุกเงื่อนไข
where: { categoryId: 1, price: { gt: 1000 } }

// OR: ตรงอย่างใดอย่างหนึ่ง
where: {
  OR: [
    { name: { contains: 'phone' } },
    { description: { contains: 'phone' } },
  ],
}

// NOT: ไม่ตรงเงื่อนไข
where: { NOT: { categoryId: 1 } }

// ผสม: (categoryId = 1) AND (ชื่อมี a OR ชื่อมี b)
where: {
  categoryId: 1,
  OR: [{ name: { contains: 'a' } }, { name: { contains: 'b' } }],
}
```

### 8.4 สร้าง `where` แบบไดนามิก (หัวใจของข้อสอบ filter)

โจทย์มักบอกว่า "ถ้า client ส่ง `?q=` มา ให้ค้นหาชื่อ, ถ้าส่ง `?minPrice=` ให้กรองราคาขั้นต่ำ, ถ้าไม่ส่งก็ไม่ต้องกรอง"

วิธีเขียนแบบเข้าใจง่ายที่สุด (เริ่มจาก object ว่าง แล้วค่อยเติมทีละเงื่อนไข):

```js
const where = {}

if (q) {
  where.name = { contains: q }
}

if (categoryId !== undefined) {
  where.categoryId = categoryId
}

if (minPrice !== undefined || maxPrice !== undefined) {
  where.price = {}
  if (minPrice !== undefined) where.price.gte = minPrice
  if (maxPrice !== undefined) where.price.lte = maxPrice
}

const [items, total] = await prisma.$transaction([
  prisma.product.findMany({ where, skip, take }),
  prisma.product.count({ where }),
])
```

⚠️ **กับดัก:** ถ้าเขียน `if (minPrice)` แล้ว `minPrice = 0` เงื่อนไขจะถูกข้าม (เพราะ 0 เป็น falsy) ให้ใช้ `!== undefined`

### 8.5 Sorting

```js
orderBy: { price: 'asc' }                     // น้อย → มาก
orderBy: { price: 'desc' }                    // มาก → น้อย
orderBy: [{ price: 'desc' }, { name: 'asc' }] // เรียงราคาก่อน ถ้าเท่ากันเรียงชื่อ
orderBy: { category: { name: 'asc' } }        // เรียงตามชื่อของหมวดหมู่ (field ใน relation)
```

ถ้ารับค่าเรียงจาก client (`?sortBy=price&order=desc`) ให้ตรวจด้วย Zod enum ก่อน (เพื่อไม่ให้ใส่ชื่อ field มั่ว ๆ)

```js
orderBy: { [sortBy]: order }     // [ ] คือ "ใช้ค่าในตัวแปรเป็นชื่อ key"
```

---

## 9. Relations ใน Prisma

### 9.1 ปัญหา: ดึงสินค้าแล้วอยากได้ชื่อหมวดหมู่ด้วย

ถ้า `findMany` ธรรมดา จะได้แค่:

```json
{ "id": 1, "name": "iPhone", "price": 30000, "categoryId": 1 }
```

อยากได้ข้อมูลหมวดหมู่ทั้งก้อนต้องใช้ `include`

### 9.2 `include`: เอาของตัวเอง + เอาของที่เชื่อมมาด้วย

```js
await prisma.product.findMany({ include: { category: true } })
```

ผลลัพธ์:

```json
{ "id": 1, "name": "iPhone", "price": 30000, "categoryId": 1,
  "category": { "id": 1, "name": "Phone" } }
```

ฝั่งกลับกัน (หมวดหมู่ + สินค้าทั้งหมดในหมวด):

```js
await prisma.category.findMany({ include: { products: true } })
```

### 9.3 `select`: เลือกเฉพาะ field ที่ต้องการ

```js
await prisma.product.findMany({
  select: { id: true, name: true },
})
// ได้แค่ { id, name } ตัด field อื่นทิ้ง
```

เลือกเฉพาะบาง field ของ relation ด้วย:

```js
await prisma.product.findMany({
  select: {
    id: true,
    name: true,
    category: { select: { name: true } },
  },
})
// { id: 1, name: 'iPhone', category: { name: 'Phone' } }
```

### 9.3.1 เลือก `include` หรือ `select` ดี

| | `include` | `select` |
|---|---|---|
| ได้ field ของตัวเองครบ | ✅ | ❌ (ได้เฉพาะที่เลือก) |
| เพิ่ม relation | ✅ | ✅ |
| ใช้พร้อมกันใน level เดียว | ❌ **ห้าม** | ❌ **ห้าม** |

> ถ้า spec บอกให้ตอบ field แค่บางตัว → ใช้ `select`
> ถ้า spec บอกให้ตอบทุก field + ข้อมูลที่เชื่อม → ใช้ `include`

### 9.4 Nested (ซ้อนหลายชั้น)

```js
await prisma.category.findMany({
  include: {
    products: {
      include: { reviews: true },   // category -> products -> reviews
    },
  },
})
```

### 9.5 กรอง/เรียง/จำกัด ข้อมูลใน relation

```js
await prisma.category.findMany({
  include: {
    products: {
      where: { price: { gt: 1000 } },   // เอาเฉพาะสินค้าแพงกว่า 1000
      orderBy: { price: 'asc' },
      take: 5,                          // เอาแค่ 5 ชิ้น
    },
  },
})
```

### 9.6 นับจำนวนของที่เชื่อม

```js
await prisma.category.findMany({
  include: { _count: { select: { products: true } } },
})
// { id: 1, name: 'Phone', _count: { products: 2 } }
```

### 9.7 กรอง "ตัวแม่" ด้วยเงื่อนไขของ "ตัวลูก"

โจทย์ประเภท "หาหมวดหมู่ที่มีสินค้าแพงกว่า 1000"

```js
// some = มีลูก "อย่างน้อย 1 ตัว" ที่ตรงเงื่อนไข
await prisma.category.findMany({
  where: { products: { some: { price: { gt: 1000 } } } },
})

// every = ลูก "ทุกตัว" ตรงเงื่อนไข
await prisma.category.findMany({
  where: { products: { every: { price: { gt: 1000 } } } },
})

// none = "ไม่มีลูกตัวไหน" ตรงเงื่อนไข / ไม่มีลูกเลยก็ได้
await prisma.category.findMany({
  where: { products: { none: {} } },     // หมวดที่ไม่มีสินค้าเลย
})
```

กรองฝั่งลูกด้วยเงื่อนไขของแม่ (ฝั่ง "หลาย → หนึ่ง") เขียนตรง ๆ ได้เลย:

```js
await prisma.product.findMany({
  where: { category: { name: 'Phone' } },
})
```

### 9.8 สร้างข้อมูลที่มี relation

**วิธีที่ง่ายที่สุด:** ใส่ foreign key ตรง ๆ

```js
await prisma.product.create({
  data: { name: 'iPhone', price: 30000, categoryId: 1 },
})
```

หรือใช้ `connect` (บอกว่า "เชื่อมกับตัวที่มีอยู่แล้ว")

```js
await prisma.product.create({
  data: {
    name: 'iPhone',
    price: 30000,
    category: { connect: { id: 1 } },
  },
})
```

> เลือกอย่างใดอย่างหนึ่ง **อย่าปนกัน** (ใส่ทั้ง `categoryId` และ `category: {connect}` ใน data เดียวกันจะ error)

ถ้า `categoryId: 999` ไม่มีอยู่จริง จะเกิด error:
- ใช้ `categoryId` ตรง ๆ → `P2003` (foreign key fail)
- ใช้ `connect` → `P2025` (หา record ไม่เจอ)

**สร้างแม่พร้อมลูก**

```js
await prisma.category.create({
  data: {
    name: 'Tablet',
    products: { create: [{ name: 'iPad', price: 20000 }] },
  },
})
```

**ตารางกลาง Many-to-Many**

```js
await prisma.student.update({
  where: { id: 1 },
  data: { courses: { connect: [{ id: 10 }, { id: 11 }] } },   // เพิ่มวิชา
})
// disconnect = เอาออก, set = แทนที่ทั้งหมด
```

---

## 10. Zod: ตรวจข้อมูลที่ส่งเข้ามา

### 10.1 ทำไมต้องใช้

ข้อมูลที่ client ส่งมา **เชื่อไม่ได้** เช่น ส่ง `price: "abc"`, ไม่ส่ง `name`, ส่ง `page: -1` ถ้าปล่อยเข้า Prisma ตรง ๆ จะพังหรือได้ข้อมูลขยะ → ใช้ Zod ตรวจก่อน

### 10.2 Zod ทำงานยังไง

1. เราสร้าง **schema** (แบบฟอร์มว่าข้อมูลควรหน้าตายังไง)
2. ส่งข้อมูลให้ schema ตรวจ
3. ผ่าน → ได้ข้อมูลที่ถูกต้อง (และแปลงชนิดแล้ว)  ไม่ผ่าน → ได้ **ZodError**

```js
import { z } from 'zod'

const productSchema = z.object({
  name: z.string().min(1).max(100),
  price: z.number().positive(),
})

productSchema.parse({ name: 'iPhone', price: 30000 })   // ✅ คืน { name, price }
productSchema.parse({ name: '', price: -5 })            // ❌ throw ZodError
```

### 10.3 ชนิดข้อมูลพื้นฐาน

```js
z.string()
z.number()
z.boolean()
z.date()
z.array(z.string())                // array ของ string
z.enum(['active', 'inactive'])     // ต้องเป็นหนึ่งในนี้เท่านั้น
z.object({ ... })
```

### 10.4 เงื่อนไขเพิ่มเติม

```js
// string
z.string().min(3)                      // ยาวอย่างน้อย 3 ตัว
z.string().max(50)
z.string().trim()                      // ตัดช่องว่างหัวท้ายก่อนตรวจ
z.string().email()                     // รูปแบบอีเมล
z.string().regex(/^\d{10}$/)           // ตรงกับ pattern

// number
z.number().int()                       // จำนวนเต็มเท่านั้น
z.number().positive()                  // > 0
z.number().nonnegative()               // >= 0
z.number().min(1).max(100)

// ใส่ข้อความ error เอง
z.string().min(1, 'name is required')
```

### 10.5 optional / default / nullable

```js
z.string().optional()           // ไม่ส่งมาก็ได้ (undefined)
z.string().nullable()           // ส่ง null มาได้
z.string().default('N/A')       // ไม่ส่งมา → ใช้ 'N/A'
z.number().default(10)
```

### 10.6 ⭐ `z.coerce`: แปลงชนิดก่อนตรวจ (สำคัญมากสำหรับ query/params)

`req.query` และ `req.params` เป็น string เสมอ:

```js
z.number().parse('5')            // ❌ error (เพราะ '5' เป็น string)
z.coerce.number().parse('5')     // ✅ ได้ 5 (แปลงให้ก่อน)
z.coerce.number().parse('abc')   // ❌ error (แปลงเป็น NaN ไม่ได้)
```

Schema สำหรับ query ของหน้า list:

```js
const listQuerySchema = z.object({
  page: z.coerce.number().int().min(1).default(1),
  pageSize: z.coerce.number().int().min(1).max(100).default(10),
  q: z.string().trim().optional(),
  minPrice: z.coerce.number().nonnegative().optional(),
  maxPrice: z.coerce.number().nonnegative().optional(),
})
```

Schema สำหรับ `:id` ใน URL:

```js
const idParamSchema = z.object({
  id: z.coerce.number().int().positive(),
})
```

> ⚠️ `z.coerce.number()` กับค่าว่าง `''` จะได้ `0` และ `z.coerce.boolean()` กับ `'false'` จะได้ `true` (เพราะ string ไม่ว่างถือว่าจริง) ถ้า spec ต้องการจัดการกรณีนี้ ให้ระวังและทดสอบ

### 10.7 `parse` vs `safeParse`

```js
// parse: ผิด → throw ZodError (เหมาะกับการส่งต่อให้ error handler ส่วนกลาง)
const data = productSchema.parse(req.body)

// safeParse: ผิด → ไม่ throw แต่คืน { success: false, error }
const result = productSchema.safeParse(req.body)
if (!result.success) {
  return res.status(400).json({ errors: result.error.issues })
}
const data = result.data      // ข้อมูลที่ผ่านแล้ว
```

เราจะใช้ `parse` ใน `try/catch` แล้ว `next(err)` เพื่อให้ error handler ส่วนกลางจัดการ

### 10.8 เงื่อนไขซับซ้อน: `refine`

```js
const rangeSchema = z
  .object({
    minPrice: z.coerce.number().optional(),
    maxPrice: z.coerce.number().optional(),
  })
  .refine(
    (d) => d.minPrice === undefined || d.maxPrice === undefined || d.minPrice <= d.maxPrice,
    { message: 'minPrice must be less than or equal to maxPrice', path: ['minPrice'] },
  )
```

`refine` = "ตรวจด้วยฟังก์ชันของเราเอง" ถ้าคืน `false` ถือว่าไม่ผ่าน

### 10.9 สร้าง schema สำหรับ PATCH / ใช้ซ้ำ

```js
const createSchema = z.object({ name: z.string().min(1), price: z.number().positive() })

const updateSchema = createSchema.partial()       // ทุก field กลายเป็น optional
createSchema.pick({ name: true })                 // เอาเฉพาะ field name
createSchema.omit({ price: true })                // ตัด field price ออก
createSchema.extend({ sku: z.string() })          // เพิ่ม field
createSchema.strict()                             // ห้ามมี field แปลกปลอมเกินที่กำหนด
```

### 10.10 รูปแบบ error ของ Zod

```js
try {
  productSchema.parse({ name: '', price: -5 })
} catch (err) {
  console.log(err.issues)
}
// [
//   { code: 'too_small', path: ['name'], message: '...' },
//   { code: 'too_small', path: ['price'], message: '...' },
// ]
```

- `err.issues` = array ของปัญหาทั้งหมด (ใช้ได้ทั้ง Zod 3 และ 4)
- `path` = ชื่อ field ที่ผิด (เป็น array เช่น `['address', 'city']`)
- `message` = ข้อความ

แปลงให้อ่านง่าย:

```js
const errors = err.issues.map((i) => ({
  field: i.path.join('.'),
  message: i.message,
}))
```

### 10.11 Zod 3 vs Zod 4 (เช็กเวอร์ชันใน package.json)

| เรื่อง | Zod 3 | Zod 4 |
|---|---|---|
| รายการ error | `err.issues` (และ `err.errors`) | `err.issues` |
| จัดรูป error | `err.flatten()` | `z.flattenError(err)` |
| อีเมล | `z.string().email()` | `z.email()` (แบบเดิมยังใช้ได้) |

**ใช้ `err.issues` ปลอดภัยที่สุด ใช้ได้ทั้งคู่**

### 10.12 ตัวอย่างใช้ใน route

```js
router.post('/', async (req, res, next) => {
  try {
    const data = createSchema.parse(req.body)          // ตรวจ body
    const created = await prisma.product.create({ data })
    res.status(201).json(created)
  } catch (err) {
    next(err)             // ถ้า ZodError → error handler ส่วนกลางตอบ 400
  }
})

router.get('/:id', async (req, res, next) => {
  try {
    const { id } = idParamSchema.parse(req.params)     // ตรวจ id (กลายเป็น number แล้ว)
    const item = await prisma.product.findUnique({ where: { id } })
    if (!item) return res.status(404).json({ message: 'Product not found' })
    res.json(item)
  } catch (err) {
    next(err)
  }
})
```

### 10.13 Middleware `validate` (เขียนครั้งเดียว ใช้ซ้ำได้) *(ไม่บังคับ)*

```js
const validate = (schema, source = 'body') => (req, res, next) => {
  const result = schema.safeParse(req[source])
  if (!result.success) return next(result.error)       // ส่ง ZodError ไป error handler
  req.validated = { ...(req.validated || {}), [source]: result.data }
  next()
}

router.post('/', validate(createSchema), handler)
router.get('/', validate(listQuerySchema, 'query'), handler)
// ใน handler อ่านผลที่ตรวจแล้วจาก req.validated.body / req.validated.query
```

> ใน Express 5 `req.query` เขียนทับไม่ได้ จึงเก็บผลใน `req.validated`
> ถ้ายังไม่คล่อง ใช้แบบ 10.12 (parse ในแต่ละ route) ก็เพียงพอ

---

## 11. Error Handler ส่วนกลาง

### 11.1 ทำไมต้องมี

ถ้าไม่มี ทุก route ต้องเขียนจัดการ error ซ้ำ ๆ และตอบไม่เหมือนกัน เรารวมไว้ **จุดเดียว** แล้วทุก route แค่ `next(err)`

### 11.2 ที่มาของ error และ status ที่ควรตอบ

| error มาจาก | บอกได้ยังไง | status |
|---|---|---|
| Zod ตรวจไม่ผ่าน | `err instanceof ZodError` | **400** |
| JSON ที่ส่งมาพัง | `err.type === 'entity.parse.failed'` | **400** |
| Prisma: ไม่พบ record | `err.code === 'P2025'` | **404** |
| Prisma: ค่าซ้ำ (unique) | `err.code === 'P2002'` | **409** |
| Prisma: foreign key ผิด | `err.code === 'P2003'` | **400** (หรือ 409 ดู spec) |
| อย่างอื่นที่ไม่คาดคิด | - | **500** |

### 11.3 โค้ดเต็ม

```js
import { ZodError } from 'zod'
import { Prisma } from '@prisma/client'      // path ให้ตรงกับที่ template ใช้ (บางโปรเจกต์ import จากโฟลเดอร์ generated)

export function errorHandler(err, req, res, next) {
  // 1) Zod ตรวจไม่ผ่าน
  if (err instanceof ZodError) {
    return res.status(400).json({
      message: 'Validation failed',
      errors: err.issues.map((i) => ({
        field: i.path.join('.'),
        message: i.message,
      })),
    })
  }

  // 2) body ไม่ใช่ JSON ที่ถูกต้อง
  if (err.type === 'entity.parse.failed') {
    return res.status(400).json({ message: 'Invalid JSON' })
  }

  // 3) error จาก Prisma ที่มีรหัส
  if (err instanceof Prisma.PrismaClientKnownRequestError) {
    if (err.code === 'P2025') {
      return res.status(404).json({ message: 'Record not found' })
    }
    if (err.code === 'P2002') {
      return res.status(409).json({ message: 'Duplicate value' })
    }
    if (err.code === 'P2003') {
      return res.status(400).json({ message: 'Invalid reference' })
    }
  }

  // 4) ส่ง data ผิดรูปให้ Prisma
  if (err instanceof Prisma.PrismaClientValidationError) {
    return res.status(400).json({ message: 'Invalid data' })
  }

  // 5) error ที่เราโยนเองพร้อม status
  if (err.status) {
    return res.status(err.status).json({ message: err.message })
  }

  // 6) อื่น ๆ
  console.error(err)                  // log ไว้ดูตอน debug
  res.status(500).json({ message: 'Internal server error' })
}
```

### 11.4 ติดตั้งใน app (ลำดับสำคัญ!)

```js
app.use(express.json())                       // 1. อ่าน JSON
app.use('/products', productRouter)           // 2. routes
app.use((req, res) => {                       // 3. ไม่เจอ route ไหนเลย → 404
  res.status(404).json({ message: 'Route not found' })
})
app.use(errorHandler)                         // 4. error handler อยู่ท้ายสุด
```

### 11.5 โยน error เองให้ตอบ status ที่ต้องการ (ทางเลือก)

```js
export class AppError extends Error {
  constructor(status, message) {
    super(message)
    this.status = status
  }
}

// ใน route:
if (!product) throw new AppError(404, 'Product not found')
// ข้อ 5) ใน errorHandler จะจับ err.status แล้วตอบให้เอง
```

> ⚠️ **รูปแบบ JSON ของ error (ชื่อ field เช่น `message` หรือ `error`) ต้องตรง spec ข้อสอบ** ตัวอย่างข้างบนเป็นแค่แนวทาง

---

## 12. ประกอบทุกอย่างเป็นโปรเจกต์เล็ก ๆ ทีละขั้น

เป้าหมาย: ทำ API ของ "สินค้า" ให้ครบ (มีแบ่งหน้า, กรอง, relation, validation, error handler)

### ขั้น 0: โครงไฟล์ (ตัวอย่าง ของ template อาจต่าง ให้ยึดของ template)

```
project/
├─ .env
├─ package.json
├─ prisma/schema.prisma
└─ src/
   ├─ app.js            # สร้าง express app, ต่อ middleware/routes
   ├─ prisma.js         # PrismaClient (template ให้มา)
   ├─ schemas.js        # Zod schemas
   ├─ errorHandler.js
   └─ routes/products.js
```

### ขั้น 1: เช็กว่า server และ DB ใช้ได้

1. `npm install`
2. เช็ก `.env` ว่าชี้ `int161_exam_db`
3. `npx prisma generate`
4. `npm run dev` ต้องไม่ error และเห็นข้อความว่า server เริ่มทำงาน

### ขั้น 2: ทำ GET list แบบง่ายสุดก่อน

```js
router.get('/', async (req, res, next) => {
  try {
    const items = await prisma.product.findMany()
    res.json(items)
  } catch (err) {
    next(err)
  }
})
```
รัน test → ดูว่าผ่านเคสพื้นฐานไหม

### ขั้น 3: เพิ่ม Zod schema ของ query แล้วต่อ pagination

```js
// schemas.js
export const listQuerySchema = z.object({
  page: z.coerce.number().int().min(1).default(1),
  pageSize: z.coerce.number().int().min(1).max(100).default(10),
})

// routes
const { page, pageSize } = listQuerySchema.parse(req.query)
const [items, total] = await prisma.$transaction([
  prisma.product.findMany({ skip: (page - 1) * pageSize, take: pageSize, orderBy: { id: 'asc' } }),
  prisma.product.count(),
])
res.json({ data: items, page, pageSize, total, totalPages: Math.ceil(total / pageSize) })
```
รัน test อีกรอบ

### ขั้น 4: ทำ error handler กลาง

สร้าง `errorHandler.js` ตามหัวข้อ 11.3 แล้วเพิ่ม `app.use(errorHandler)` ท้ายสุด
ลองยิง `GET /products?page=abc` ต้องได้ **400**

### ขั้น 5: เพิ่ม filter

เพิ่ม field (`q`, `minPrice`, `maxPrice`, `categoryId`) ใน schema แล้วสร้าง `where` ตามหัวข้อ 8.4 อย่าลืมใส่ `where` ใน `count`

### ขั้น 6: เพิ่ม relation

ใส่ `include: { category: true }` (หรือ `select`) ตามที่ spec บอก

### ขั้น 7: ทำ GET by id → POST → PUT/PATCH → DELETE ทีละอัน

ทุกอัน:
1. ตรวจ input ด้วย Zod
2. เรียก Prisma
3. ตอบ status ที่ถูก (200/201/204)
4. `catch` แล้ว `next(err)`

รัน test หลังจบแต่ละ endpoint

### ขั้น 8: เก็บรายละเอียด

- id ที่ไม่ใช่ตัวเลข → 400
- id ที่ไม่มีอยู่จริง → 404
- body ขาด field → 400
- ค่าซ้ำ → 409
- foreign key ไม่มีจริง → ตาม spec

---

## 13. วิธีทำข้อสอบจริง (ลำดับที่แนะนำ)

1. **อ่านโจทย์ทั้งหมดก่อน 1 รอบ** (อย่าเพิ่งเขียน) จดว่ามีกี่ endpoint แต่ละอันรับอะไรและตอบอะไร
2. **ทำ checklist เริ่มต้น** (หัวข้อ 12 ขั้น 1)
3. เลือก endpoint ที่ง่ายที่สุดทำก่อน เพื่อให้มี test ผ่านและมั่นใจ
4. **รัน test บ่อย ๆ** หลังทำแต่ละส่วน (ไม่ใช่เขียนทั้งหมดแล้วค่อยรัน)
5. **อ่านข้อความที่ test fail** มันมักบอกว่าคาดหวัง status/body อะไร เทียบกับที่เราตอบจริง
6. ยึด **spec** เป็นหลัก (ชื่อ field, status code, ข้อความ) มากกว่าตัวอย่างในโน้ต
7. ถ้าติดนาน → ข้ามไปทำข้ออื่นก่อน แล้วค่อยกลับมา
8. ช่วง 10 นาทีท้าย: เช็ก edge case และ error handling ที่อาจหลุด

---

## 14. อ่าน error ให้เป็น + ตารางแก้ปัญหา

### 14.1 วิธีอ่าน error ในเทอร์มินัล

1. ดู **บรรทัดแรกสุด** ของ error (มักบอกชนิดและสาเหตุ)
2. หาบรรทัดที่มี **path ไฟล์ของเรา** (เช่น `src/routes/products.js:25`) บรรทัดนั้นคือจุดที่เกิดปัญหา
3. อ่านข้อความทั้งประโยค Prisma มักบอกชัดว่า field ไหนผิด

### 14.2 ตารางอาการ → สาเหตุ

| อาการ | สาเหตุที่พบบ่อย | วิธีแก้ |
|---|---|---|
| `Cannot find module` | ยังไม่ `npm install` / path import ผิด / ลืม `.js` | ติดตั้ง/แก้ path |
| `prisma.xxx is undefined` | ชื่อ model ไม่ตรง / ยังไม่ generate | ดูชื่อใน schema แล้ว `npx prisma generate` |
| `Unknown argument ...` | ชื่อ field ผิด | เทียบกับ `schema.prisma` |
| `req.body` เป็น `undefined` | ลืม `app.use(express.json())` | เพิ่มก่อน routes |
| request ค้าง ไม่ตอบ | ลืม `res.json()` / ลืมเรียก `next()` | ตรวจว่าทุกทางมีตอบกลับ |
| ได้ 500 แทนที่จะเป็น 400/404 | error ไม่เข้า error handler หรือ handler ไม่จับกรณีนั้น | ตรวจ `next(err)`, ลำดับ middleware, เงื่อนไขใน handler |
| error handler ไม่ทำงานเลย | ไม่ได้มี 4 parameter หรือวางไว้ก่อน routes | แก้ให้ครบ `(err, req, res, next)` และวางไว้ท้ายสุด |
| id ใช้ไม่ได้ / Prisma บ่นชนิดข้อมูล | ส่ง string แทน number | ใช้ `z.coerce.number()` |
| `total` ไม่ตรงกับ filter | `count` ไม่ได้ใส่ `where` | ใส่ `where` เดียวกับ `findMany` |
| price ใน JSON เป็น `"100.00"` | Prisma `Decimal` ถูกแปลงเป็น string | แปลงเป็น `Number(...)` ถ้า spec ต้องการเป็นตัวเลข |
| `Do not know how to serialize a BigInt` | field เป็น BigInt | แปลงเป็น `Number()` หรือ `String()` |
| `P2002` | ค่า unique ซ้ำ | ตอบ 409 |
| `P2003` | foreign key ไม่ถูกต้อง หรือ ลบแถวที่ยังมีลูกอยู่ | ตอบ 400 (หรือ 409) |
| `P2025` | update/delete แล้วหาแถวไม่เจอ | ตอบ 404 |
| `Port 3000 already in use` | มี server เก่ายังรันอยู่ | ปิด process เก่า (Ctrl+C) |
| แก้โค้ดแล้วไม่เปลี่ยน | server ยังไม่ restart | restart server (หรือใช้ `--watch`/nodemon) |

---

## 15. พจนานุกรมศัพท์

| ศัพท์ | ความหมายง่าย ๆ |
|---|---|
| API | ช่องทางให้โปรแกรมคุยกัน |
| Endpoint | URL + method หนึ่ง ๆ เช่น `GET /products` |
| Request / Response | คำขอ / คำตอบ |
| Route | การผูก "URL + method" เข้ากับฟังก์ชันที่ทำงาน |
| Middleware | ฟังก์ชันดักกลางทาง `(req, res, next)` |
| Query string | ส่วนหลัง `?` ใน URL เช่น `?page=2` |
| Route param | ส่วนใน path เช่น `/products/:id` |
| Body | ข้อมูลที่แนบมากับคำขอ (มักเป็น JSON) |
| JSON | รูปแบบข้อมูลข้อความ `{ "key": "value" }` |
| ORM | ตัวแปลง JavaScript ↔ ฐานข้อมูล (Prisma คือ ORM) |
| Schema | แบบแผนของข้อมูล (Prisma schema = โครงตาราง, Zod schema = กฎตรวจข้อมูล) |
| Model | ตาราง 1 ตารางใน Prisma |
| Primary key | คอลัมน์ที่ใช้ระบุแถวแบบไม่ซ้ำ (`id`) |
| Foreign key | คอลัมน์ที่ชี้ไปยัง id ของอีกตาราง |
| Relation | ความสัมพันธ์ระหว่างตาราง |
| Pagination | การแบ่งหน้า |
| Validation | การตรวจความถูกต้องของข้อมูล |
| Coerce | แปลงชนิดข้อมูล เช่น string → number |
| Exception / Error | เหตุการณ์ผิดพลาดระหว่างทำงาน |
| Transaction | ชุดคำสั่งที่ทำพร้อมกัน/สำเร็จทั้งหมดหรือไม่สำเร็จเลย |
| Falsy | ค่าที่ถูกมองเป็นเท็จใน `if` (`0`, `''`, `null`, `undefined`, `false`, `NaN`) |

---

## 16. แบบฝึกหัดสำหรับซ้อม (ทำเองก่อนค่อยดูเฉลย/ถาม)

สมมติมี `Category` (id, name) และ `Product` (id, name, price, description?, categoryId)

**ข้อ 1: GET `/products`**
- รับ `page` (default 1), `pageSize` (default 10, สูงสุด 50)
- รับ `q` ค้นหาจากชื่อ, `minPrice`, `maxPrice`, `categoryId`
- ตอบ `{ data, page, pageSize, total, totalPages }` พร้อมข้อมูลหมวดหมู่ใน `category`
- ค่า query ผิดรูปแบบ → 400

**ข้อ 2: GET `/products/:id`**
- id ไม่ใช่เลขจำนวนเต็มบวก → 400
- ไม่พบสินค้า → 404
- พบ → 200 พร้อม `category`

**ข้อ 3: POST `/products`**
- body: `name` (ต้องมี, 1–100 ตัว), `price` (มากกว่า 0), `description` (ไม่บังคับ), `categoryId` (จำนวนเต็มบวก)
- ผ่าน → 201 + ข้อมูลที่สร้าง
- `categoryId` ที่ไม่มีอยู่จริง → 400
- ข้อมูลไม่ครบ/ผิดรูปแบบ → 400

**ข้อ 4: DELETE `/products/:id`**
- สำเร็จ → 204
- ไม่พบ → 404

**ข้อ 5: GET `/categories`**
- ตอบทุกหมวดหมู่พร้อมจำนวนสินค้า (`_count`)
- รับ `?hasProducts=true` → เอาเฉพาะหมวดที่มีสินค้าอย่างน้อย 1 ชิ้น (ใช้ `some`)

**ข้อ 6: Error handler**
- ZodError → 400, `P2025` → 404, `P2002` → 409, อื่น ๆ → 500
- route ที่ไม่มี → 404

> ทำเสร็จแล้วจะรู้ว่าเข้าใจจริงหรือยัง ถ้าติดตรงไหน บอกผมได้เลยว่าข้อไหน
> ผมจะอธิบายทีละขั้นหรือออกโจทย์จำลองแบบ spec ข้อสอบให้เพิ่ม
