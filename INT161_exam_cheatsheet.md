# INT161 Cheat Sheet: Prisma + Zod + Error Handler

> ใช้เป็นโน้ตอ้างอิง **พิมพ์เองตาม spec ของข้อสอบ** อย่า copy ทั้งก้อนไปวาง (มี Engine ตรวจพฤติกรรม)
> ทุกตัวอย่างใช้ชื่อสมมติ (`Product`, `Category`) ให้เปลี่ยนตาม schema จริงในข้อสอบ

---

## 0. Checklist ตอนเริ่มสอบ

- [ ] อ่าน spec ทั้งหมดก่อน 1 รอบ จดว่ามีกี่ endpoint, status code, รูปแบบ response
- [ ] เช็ก `.env` → `DATABASE_URL` ชี้ไป `int161_exam_db` (ไม่ใช่ `world` / `mobile_distributor`)
- [ ] `npm install`
- [ ] ดู `package.json` ว่ามี script อะไร (`dev`, `start`, `test`)
- [ ] ดูว่า Express เป็นเวอร์ชัน 4 หรือ 5 (`npm ls express`) → มีผลกับ async error
- [ ] `npx prisma db pull` (ถ้า schema ว่าง) แล้ว `npx prisma generate`
- [ ] ดูไฟล์ที่ template เตรียมไว้ให้ (prisma client, app.js/index.js) **ก่อนเขียนทับ**
- [ ] ทำทีละ endpoint → รัน test → ไปต่อ
- [ ] อ่านข้อความ test ที่ fail ให้ละเอียด (มักบอกว่าคาดหวังอะไร)

---

## 1. Prisma: คำสั่งที่ใช้บ่อย

```bash
npx prisma db pull        # อ่าน DB เดิม -> สร้าง/อัปเดต schema.prisma
npx prisma generate       # สร้าง client ใหม่ (ต้องรันหลังแก้ schema)
npx prisma migrate dev    # สร้าง migration (ถ้าข้อสอบให้แก้ schema)
npx prisma db push        # sync schema -> DB แบบไม่สร้าง migration
npx prisma studio         # ดูข้อมูลผ่านเว็บ
npx prisma validate       # เช็ก syntax ของ schema
```

### 1.1 สร้าง PrismaClient (ดูของ template ก่อน ใช้ตามที่แจกมา)

```js
// ตัวอย่างรูปแบบ (Prisma 6.x/7 + driver adapter สำหรับ MySQL/MariaDB)
import 'dotenv/config'
import { PrismaClient } from '@prisma/client'      // บางเวอร์ชัน path ต่างกัน เช่น ../generated/prisma
import { PrismaMariaDb } from '@prisma/adapter-mariadb'

const adapter = new PrismaMariaDb({
  host: process.env.DATABASE_HOST,
  user: process.env.DATABASE_USER,
  password: process.env.DATABASE_PASSWORD,
  database: process.env.DATABASE_NAME,
  connectionLimit: 5,
})

export const prisma = new PrismaClient({ adapter })
```

> ⚠️ ถ้า template มีไฟล์ `prisma.js` / `db.js` ให้อยู่แล้ว **ใช้ของเดิม** อย่าเขียนใหม่

### 1.2 Schema: Relations

```prisma
// 1-N : Category (1) -> Product (N)
model Category {
  id       Int       @id @default(autoincrement())
  name     String    @unique
  products Product[]
}

model Product {
  id         Int      @id @default(autoincrement())
  name       String
  price      Decimal  @db.Decimal(10, 2)
  categoryId Int
  category   Category @relation(fields: [categoryId], references: [id], onDelete: Restrict)

  @@index([categoryId])
}

// N-N แบบ implicit (Prisma สร้างตารางกลางให้)
model Student {
  id      Int      @id @default(autoincrement())
  courses Course[]
}
model Course {
  id       Int       @id @default(autoincrement())
  students Student[]
}

// N-N แบบ explicit (มี field เพิ่มในตารางกลาง)
model Enrollment {
  studentId Int
  courseId  Int
  grade     String?
  student   Student @relation(fields: [studentId], references: [id])
  course    Course  @relation(fields: [courseId], references: [id])
  @@id([studentId, courseId])
}
```

`onDelete` : `Cascade` (ลบลูกตาม) / `Restrict` (ห้ามลบถ้ามีลูก) / `SetNull` (ต้อง field เป็น optional) / `NoAction`

---

## 2. Prisma: CRUD พื้นฐาน

```js
// อ่านหลายรายการ
const list = await prisma.product.findMany()

// อ่านตัวเดียว (ต้องใช้ field unique/id)
const one = await prisma.product.findUnique({ where: { id } })      // ไม่เจอ -> null
const first = await prisma.product.findFirst({ where: { name } })   // field ไม่ unique ก็ได้

// เจอหรือ throw (error code P2025)
const must = await prisma.product.findUniqueOrThrow({ where: { id } })

// สร้าง
const created = await prisma.product.create({ data: { name, price, categoryId } })

// แก้ไข (ไม่เจอ -> throw P2025)
const updated = await prisma.product.update({ where: { id }, data: { price } })

// ลบ (ไม่เจอ -> throw P2025)
const deleted = await prisma.product.delete({ where: { id } })

// หลายรายการ
await prisma.product.createMany({ data: [{...}, {...}] })
await prisma.product.updateMany({ where: {...}, data: {...} })   // คืน { count }
await prisma.product.deleteMany({ where: {...} })                // คืน { count }

// upsert
await prisma.product.upsert({ where: { id }, update: {...}, create: {...} })

// นับ / aggregate
const n = await prisma.product.count({ where })
const agg = await prisma.product.aggregate({ _avg: { price: true }, _max: { price: true } })
const grp = await prisma.product.groupBy({ by: ['categoryId'], _count: { _all: true } })
```

---

## 3. Pagination

### 3.1 สูตร

```
skip = (page - 1) * pageSize
take = pageSize
totalPages = Math.ceil(total / pageSize)
```

### 3.2 ตัวอย่าง route

```js
router.get('/products', async (req, res, next) => {
  try {
    const { page, pageSize } = querySchema.parse(req.query)   // coerce เป็น number แล้ว

    const [items, total] = await prisma.$transaction([
      prisma.product.findMany({
        skip: (page - 1) * pageSize,
        take: pageSize,
        orderBy: { id: 'asc' },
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

> ⚠️ **ชื่อ field ใน response ต้องตรง spec ข้อสอบ** (เช่น `items` vs `data`, `limit` vs `pageSize`) ดู spec ก่อนเสมอ
> ⚠️ ถ้ามี `where` ต้องใส่ `where` ให้ทั้ง `findMany` และ `count` (ไม่งั้น total ผิด)
> ⚠️ ค่า page ต้องเป็นจำนวนเต็ม ≥ 1, pageSize ต้องมีเพดาน (เช่น ≤ 100) ถ้า spec กำหนด

### 3.3 Cursor pagination (เผื่อโจทย์ถาม)

```js
const items = await prisma.product.findMany({
  take: 10,
  skip: cursor ? 1 : 0,                       // ข้ามตัว cursor เอง
  cursor: cursor ? { id: cursor } : undefined,
  orderBy: { id: 'asc' },
})
const nextCursor = items.length ? items[items.length - 1].id : null
```

---

## 4. Data Filtering

### 4.1 Operators

| ต้องการ | Prisma |
|---|---|
| เท่ากับ | `{ name: 'abc' }` หรือ `{ name: { equals: 'abc' } }` |
| ไม่เท่ากับ | `{ name: { not: 'abc' } }` |
| มีคำนี้ | `{ name: { contains: 'ab' } }` |
| ขึ้นต้น / ลงท้าย | `startsWith` / `endsWith` |
| มากกว่า / น้อยกว่า | `gt` / `gte` / `lt` / `lte` |
| อยู่ในชุด | `{ id: { in: [1,2,3] } }` / `notIn` |
| เป็น null | `{ deletedAt: null }` / `{ deletedAt: { not: null } }` |
| และ | `AND: [ {...}, {...} ]` (หรือใส่หลาย field ใน object เดียว) |
| หรือ | `OR: [ {...}, {...} ]` |
| ไม่ใช่ | `NOT: { ... }` |

> MySQL: `contains` ปกติ **ไม่สนตัวพิมพ์เล็กใหญ่** (ขึ้นกับ collation) ไม่ต้องใส่ `mode: 'insensitive'` (ใส่แล้วอาจ error บน MySQL)

### 4.2 สร้าง `where` แบบ dynamic (ใส่เฉพาะที่ client ส่งมา)

```js
const { q, minPrice, maxPrice, categoryId } = query   // ผ่าน zod แล้ว

const where = {
  ...(q && { name: { contains: q } }),
  ...(categoryId !== undefined && { categoryId }),
  ...((minPrice !== undefined || maxPrice !== undefined) && {
    price: {
      ...(minPrice !== undefined && { gte: minPrice }),
      ...(maxPrice !== undefined && { lte: maxPrice }),
    },
  }),
}

const [items, total] = await prisma.$transaction([
  prisma.product.findMany({ where, skip, take, orderBy }),
  prisma.product.count({ where }),
])
```

> ระวัง: `if (minPrice)` จะพลาดเมื่อค่าเป็น `0` ให้เช็ก `!== undefined`

### 4.3 ค้นหาหลาย field

```js
where: {
  OR: [
    { name: { contains: q } },
    { description: { contains: q } },
  ],
}
```

### 4.4 Sorting

```js
orderBy: { price: 'desc' }
orderBy: [{ price: 'desc' }, { name: 'asc' }]     // หลายเงื่อนไข
orderBy: { category: { name: 'asc' } }            // เรียงตาม field ใน relation

// sort จาก query เช่น ?sortBy=price&order=desc  (ควร whitelist ด้วย zod enum)
orderBy: { [sortBy]: order }
```

### 4.5 กรองผ่าน relation

```js
// Category ที่มีสินค้าอย่างน้อย 1 ชิ้นแพงกว่า 1000
prisma.category.findMany({ where: { products: { some: { price: { gt: 1000 } } } } })

// Category ที่สินค้าทุกชิ้นแพงกว่า 1000
prisma.category.findMany({ where: { products: { every: { price: { gt: 1000 } } } } })

// Category ที่ไม่มีสินค้าเลย
prisma.category.findMany({ where: { products: { none: {} } } })

// ฝั่ง N->1 ใช้ is / isNot หรือใส่ object ตรง ๆ
prisma.product.findMany({ where: { category: { name: 'Phone' } } })
```

---

## 5. Relations: include / select

```js
// include: ได้ field ของตัวเอง + relation ที่ระบุ
prisma.product.findMany({ include: { category: true } })

// select: เลือกเฉพาะ field ที่ต้องการ
prisma.product.findMany({ select: { id: true, name: true } })

// select + relation
prisma.product.findMany({
  select: { id: true, name: true, category: { select: { name: true } } },
})

// nested include
prisma.category.findMany({
  include: { products: { include: { reviews: true } } },
})

// กรอง / เรียง / จำกัดใน relation
prisma.category.findMany({
  include: {
    products: {
      where: { price: { gt: 100 } },
      orderBy: { price: 'asc' },
      take: 5,
    },
  },
})

// นับ relation
prisma.category.findMany({ include: { _count: { select: { products: true } } } })
```

> ❌ **ห้ามใช้ `include` กับ `select` ใน level เดียวกัน** (ใช้ `select` แล้วซ้อน relation ข้างในแทน)

### 5.1 เขียน relation ตอน create / update

```js
// เชื่อมกับของที่มีอยู่
prisma.product.create({
  data: { name, price, category: { connect: { id: categoryId } } },
})
// หรือใช้ FK ตรง ๆ  (เลือกอย่างเดียว อย่าปน)
prisma.product.create({ data: { name, price, categoryId } })

// สร้างลูกพร้อมพ่อ
prisma.category.create({
  data: { name: 'Phone', products: { create: [{ name: 'A', price: 1 }] } },
})

// connectOrCreate
data: { category: { connectOrCreate: { where: { name }, create: { name } } } }

// N-N: เพิ่ม / ถอด / แทนที่ทั้งหมด
data: { courses: { connect: [{ id: 1 }, { id: 2 }] } }
data: { courses: { disconnect: [{ id: 1 }] } }
data: { courses: { set: [{ id: 3 }] } }
```

### 5.2 Transaction

```js
// แบบ array (ต่อเนื่องกัน ไม่พึ่งผลกันเอง)
await prisma.$transaction([op1, op2])

// แบบ interactive (ใช้ผลของอันแรกในอันถัดไป)
await prisma.$transaction(async (tx) => {
  const a = await tx.order.create({ data })
  await tx.stock.update({ where: { id: a.stockId }, data: { qty: { decrement: 1 } } })
})
```

---

## 6. Zod: Input Validation

> เช็กเวอร์ชันใน `package.json` (Zod 3 หรือ 4) API ต่างกันเล็กน้อย ดูหมายเหตุท้ายหัวข้อ

### 6.1 Schema พื้นฐาน

```js
import { z } from 'zod'

const createProductSchema = z.object({
  name: z.string().trim().min(1, 'name is required').max(100),
  price: z.number().positive(),
  description: z.string().max(500).optional(),
  categoryId: z.number().int().positive(),
  tags: z.array(z.string()).max(5).default([]),
  status: z.enum(['active', 'inactive']).default('active'),
})

// PATCH / update: ทุก field optional
const updateProductSchema = createProductSchema.partial()

// เลือก/ตัด field
createProductSchema.pick({ name: true, price: true })
createProductSchema.omit({ tags: true })
createProductSchema.extend({ sku: z.string() })

// ไม่อนุญาต field แปลกปลอม
createProductSchema.strict()
```

### 6.2 Query string / params (ทุกอย่างมาเป็น string → ต้อง coerce)

```js
const listQuerySchema = z.object({
  page: z.coerce.number().int().min(1).default(1),
  pageSize: z.coerce.number().int().min(1).max(100).default(10),
  q: z.string().trim().optional(),
  minPrice: z.coerce.number().nonnegative().optional(),
  maxPrice: z.coerce.number().nonnegative().optional(),
  sortBy: z.enum(['id', 'name', 'price']).default('id'),
  order: z.enum(['asc', 'desc']).default('asc'),
})

const idParamSchema = z.object({
  id: z.coerce.number().int().positive(),
})
```

> ⚠️ `z.coerce.number()` กับค่าว่าง `''` จะกลายเป็น `0` ถ้า spec บอกว่าค่าว่างต้อง error ให้เช็กเพิ่มด้วย `.refine`
> ⚠️ `z.coerce.boolean()` ไม่เหมาะกับ `"false"` (ได้ `true`) ให้ใช้ `z.enum(['true','false']).transform(v => v === 'true')`

### 6.3 refine / transform / cross-field

```js
const rangeSchema = z
  .object({ minPrice: z.coerce.number().optional(), maxPrice: z.coerce.number().optional() })
  .refine(
    (d) => d.minPrice === undefined || d.maxPrice === undefined || d.minPrice <= d.maxPrice,
    { message: 'minPrice must be <= maxPrice', path: ['minPrice'] },
  )

z.string().transform((s) => s.toLowerCase())
z.string().regex(/^[A-Z]{3}-\d{4}$/, 'invalid format')
z.string().email()            // Zod 4 ใช้ z.email() ก็ได้
z.string().datetime()         // ISO string
z.coerce.date()
```

### 6.4 parse vs safeParse

```js
// parse: ผิดจะ throw ZodError (ส่งต่อให้ error handler กลาง)
const data = createProductSchema.parse(req.body)

// safeParse: ไม่ throw ต้องเช็กเอง
const result = createProductSchema.safeParse(req.body)
if (!result.success) {
  return res.status(400).json({ message: 'Validation failed', errors: result.error.issues })
}
const data = result.data
```

### 6.5 Middleware validate (ใช้ซ้ำได้)

```js
const validate = (schema, source = 'body') => (req, res, next) => {
  const result = schema.safeParse(req[source])
  if (!result.success) return next(result.error)   // ให้ error handler กลางจัดการ
  req.validated = { ...(req.validated || {}), [source]: result.data }
  next()
}

// ใช้
router.post('/products', validate(createProductSchema), createProduct)
router.get('/products', validate(listQuerySchema, 'query'), listProducts)
// ใน handler: const { page, pageSize } = req.validated.query
```

> หมายเหตุ: Express 5 ทำให้ `req.query` อ่านอย่างเดียว (เขียนทับไม่ได้) จึงเก็บผลไว้ใน `req.validated` แทนจะปลอดภัยกว่า

### 6.6 รูปแบบ error ของ ZodError

```js
err.issues
// [{ code: 'too_small', path: ['name'], message: '...' }, ...]

// Zod 3
err.flatten()   // { formErrors: [], fieldErrors: { name: ['...'] } }
// Zod 4
z.flattenError(err)
z.treeifyError(err)

// แปลงเป็นรูปแบบที่อ่านง่าย
const errors = err.issues.map((i) => ({ field: i.path.join('.'), message: i.message }))
```

### 6.7 Zod 3 vs 4 (ที่ต้องระวัง)

- error message ตั้งแบบ `z.string().min(1, 'msg')` ใช้ได้ทั้งคู่ (Zod 4 รองรับ `{ error: 'msg' }` เพิ่ม)
- `err.errors` (Zod 3) → ใช้ `err.issues` ปลอดภัยกว่า ได้ทั้งสองเวอร์ชัน
- `.flatten()` (Zod 3) → `z.flattenError()` (Zod 4)
- `z.string().email()` ยังใช้ได้ใน Zod 4 (แค่ deprecated)

---

## 7. Centralized Error Handler

### 7.1 โครงสร้าง app

```js
import express from 'express'
const app = express()

app.use(express.json())

// ... routes ...
app.use('/products', productRouter)

// 404 สำหรับ route ที่ไม่มี (วางหลัง routes ก่อน error handler)
app.use((req, res) => {
  res.status(404).json({ message: 'Route not found' })
})

// Error handler ต้องอยู่ท้ายสุด และต้องมี 4 arguments
app.use(errorHandler)
```

### 7.2 Custom error class (ถ้าอยากโยน error เองจาก service/route)

```js
export class AppError extends Error {
  constructor(status, message, details) {
    super(message)
    this.status = status
    this.details = details
  }
}

// ใช้: throw new AppError(404, 'Product not found')
```

### 7.3 Error handler

```js
import { ZodError } from 'zod'
import { Prisma } from '@prisma/client'   // path ให้ตรงกับ template

export function errorHandler(err, req, res, next) {
  // 1) Zod validation
  if (err instanceof ZodError) {
    return res.status(400).json({
      message: 'Validation failed',
      errors: err.issues.map((i) => ({ field: i.path.join('.'), message: i.message })),
    })
  }

  // 2) JSON body พัง (express.json)
  if (err.type === 'entity.parse.failed') {
    return res.status(400).json({ message: 'Invalid JSON' })
  }

  // 3) Prisma known errors
  if (err instanceof Prisma.PrismaClientKnownRequestError) {
    switch (err.code) {
      case 'P2002': // unique constraint
        return res.status(409).json({ message: 'Duplicate value', fields: err.meta?.target })
      case 'P2003': // foreign key constraint failed
        return res.status(400).json({ message: 'Invalid reference (foreign key)' })
      case 'P2025': // record not found (update/delete/OrThrow)
        return res.status(404).json({ message: 'Record not found' })
    }
  }

  // 4) Prisma validation (ส่ง type ผิด ฯลฯ)
  if (err instanceof Prisma.PrismaClientValidationError) {
    return res.status(400).json({ message: 'Invalid data' })
  }

  // 5) Error ที่เราโยนเอง
  if (err.status) {
    return res.status(err.status).json({ message: err.message, details: err.details })
  }

  // 6) อื่น ๆ -> 500 (อย่าส่ง stack ให้ client)
  console.error(err)
  res.status(500).json({ message: 'Internal server error' })
}
```

> ⚠️ **รูปแบบ JSON ของ error และ status ต้องตรง spec** (ชื่อ field เช่น `message` / `error` / `errors`) ถ้า spec ระบุไว้ให้ทำตาม spec ก่อนตัวอย่างนี้

### 7.4 ตาราง error → status

| ที่มา | เงื่อนไข | Status |
|---|---|---|
| ZodError | input ไม่ผ่าน validation | 400 |
| JSON parse | body ไม่ใช่ JSON | 400 |
| Prisma `P2003` | FK ไม่ถูกต้อง / ลบแล้วติด FK | 400 (บางโจทย์ 409) |
| Prisma `P2025` | ไม่เจอ record | 404 |
| Prisma `P2002` | ค่า unique ซ้ำ | 409 |
| ไม่มี route | - | 404 |
| อื่น ๆ | ไม่คาดคิด | 500 |

### 7.5 Async error

```js
// Express 4: ต้อง try/catch แล้ว next(err) เอง
router.get('/:id', async (req, res, next) => {
  try {
    // ...
  } catch (err) {
    next(err)
  }
})

// หรือทำ wrapper (Express 4)
const asyncHandler = (fn) => (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next)
router.get('/:id', asyncHandler(async (req, res) => { /* ... */ }))

// Express 5: async handler ที่ throw / reject จะถูกส่งเข้า error handler ให้เองอัตโนมัติ
```

---

## 8. Template route ครบ CRUD (โครงสำหรับพิมพ์เอง)

```js
router.get('/', validate(listQuerySchema, 'query'), async (req, res, next) => {
  try {
    const { page, pageSize, q, sortBy, order } = req.validated.query
    const where = { ...(q && { name: { contains: q } }) }
    const [data, total] = await prisma.$transaction([
      prisma.product.findMany({
        where, skip: (page - 1) * pageSize, take: pageSize,
        orderBy: { [sortBy]: order }, include: { category: true },
      }),
      prisma.product.count({ where }),
    ])
    res.json({ data, page, pageSize, total, totalPages: Math.ceil(total / pageSize) })
  } catch (e) { next(e) }
})

router.get('/:id', validate(idParamSchema, 'params'), async (req, res, next) => {
  try {
    const { id } = req.validated.params
    const item = await prisma.product.findUnique({ where: { id }, include: { category: true } })
    if (!item) return res.status(404).json({ message: 'Product not found' })
    res.json(item)
  } catch (e) { next(e) }
})

router.post('/', validate(createProductSchema), async (req, res, next) => {
  try {
    const item = await prisma.product.create({ data: req.validated.body })
    res.status(201).json(item)
  } catch (e) { next(e) }
})

router.put('/:id', validate(idParamSchema, 'params'), validate(createProductSchema), async (req, res, next) => {
  try {
    const item = await prisma.product.update({
      where: { id: req.validated.params.id }, data: req.validated.body,
    })
    res.json(item)
  } catch (e) { next(e) }      // P2025 -> 404 โดย error handler
})

router.delete('/:id', validate(idParamSchema, 'params'), async (req, res, next) => {
  try {
    await prisma.product.delete({ where: { id: req.validated.params.id } })
    res.status(204).send()      // หรือ 200 + body ตาม spec
  } catch (e) { next(e) }
})
```

> `validate` ที่ใช้ซ้อนกัน 2 ตัว (params + body) ต้องไม่เขียนทับ `req.validated` (ในตัวอย่าง section 6.5 ใช้ spread แล้ว)

---

## 9. Status code ที่ใช้บ่อย

| Code | ใช้เมื่อ |
|---|---|
| 200 | สำเร็จ (GET / PUT / PATCH) |
| 201 | สร้างสำเร็จ (POST) |
| 204 | สำเร็จ ไม่มี body (DELETE) |
| 400 | ข้อมูลนำเข้าไม่ถูกต้อง |
| 404 | ไม่พบ resource / route |
| 409 | ข้อมูลซ้ำ (unique) / ขัดแย้ง |
| 422 | (บาง spec ใช้แทน 400 สำหรับ validation) |
| 500 | error ฝั่ง server |

---

## 10. แก้ปัญหาเฉพาะหน้า

| อาการ | สาเหตุที่พบบ่อย |
|---|---|
| `PrismaClient is not defined` / import ไม่เจอ | ยังไม่ `npx prisma generate` หรือ path import ไม่ตรง template |
| `Unknown argument` / `Unknown field` | ชื่อ field ผิด หรือ schema เปลี่ยนแต่ไม่ได้ generate |
| `Cannot read properties of undefined` กับ `req.body` | ลืม `app.use(express.json())` หรือส่ง Content-Type ไม่ใช่ JSON |
| ได้ `500` แทน `400/404` | error ไม่ถูกส่งเข้า `next(err)` หรือ error handler อยู่ก่อน routes |
| error handler ไม่ทำงาน | ไม่ใช่ 4 arguments `(err, req, res, next)` หรือวางไว้ก่อน routes |
| `id` เป็น string แล้ว Prisma error | ลืม `z.coerce.number()` / `Number(req.params.id)` |
| total ไม่ตรงหลัง filter | `count()` ไม่ได้ใส่ `where` เดียวกับ `findMany` |
| Decimal กลายเป็น string ใน JSON | Prisma คืน `Decimal` ถ้า spec ต้องการ number ให้แปลง `Number(x)` |
| BigInt serialize ไม่ได้ | แปลงเป็น `Number` / `String` ก่อน `res.json` |
| ลบแล้ว error FK (`P2003`) | ตรวจ `onDelete` ใน schema / ลบลูกก่อน |
| `P2002` ตอน update | แก้เป็นค่าที่ซ้ำกับ record อื่น → 409 |

---

## 11. นิสัยที่ปลอดภัยในห้องสอบ

1. เปิดโน้ตนี้ข้าง ๆ แล้ว **พิมพ์เอง** ปรับชื่อ model/field ตาม schema จริง
2. ทำทีละ endpoint → รัน test → แก้ → ไปต่อ (อย่าเขียนทั้งโปรเจกต์แล้วค่อยรันทีเดียว)
3. ให้ test เป็นตัวชี้ทาง: อ่านข้อความที่ fail ว่าคาดหวัง status / body อะไร
4. ตอบตาม **spec** ก่อนตามโน้ตนี้เสมอ (ชื่อ field, status code, ข้อความ error)
5. commit/บันทึกงานเป็นระยะ ถ้าระบบอนุญาต
6. เหลือเวลาค่อยกลับมาแก้ edge case: page เกินจำนวน, ค่าว่าง, id ไม่ใช่ตัวเลข, body ว่าง
