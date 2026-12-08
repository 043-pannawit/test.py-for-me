# INT161 ชิ้นส่วนโค้ดพร้อม comment (ใช้กับ template ที่แจก)

> แต่ละชิ้นเป็นเศษเล็ก ๆ ที่ทำหน้าที่เดียว **ไม่ใช่ endpoint ที่สมบูรณ์**
> ให้อ่าน spec ก่อน แล้วเลือกชิ้นที่ต้องใช้มา **พิมพ์ประกอบเอง** พร้อมเปลี่ยนชื่อให้ตรงโจทย์
>
> ชื่อที่ต้องเปลี่ยนตามโจทย์: `MODEL` (ชื่อ model ใน Prisma เช่น `prisma.book`), `field` / `relationName` (ชื่อ field/relation จริง)
> ตัวอย่างค่าตัวเลขเป็นแค่ตัวอย่าง ให้ใช้ค่าตาม spec (เช่น limit สูงสุด, ความยาว text)
>
> ลำดับการอ่านในแต่ละชิ้น: **ใช้ทำอะไร → โค้ด → ข้อควรระวัง**

สารบัญ: [A. Zod](#a-zod-schema) · [B. validate](#b-ต่อ-validate-เข้า-route) · [C. Prisma อ่านข้อมูล](#c-prisma-อ่านข้อมูล) · [D. Prisma เขียนข้อมูล](#d-prisma-เขียนข้อมูล) · [E. Error](#e-error) · [F. Response](#f-response) · [G. app](#g-ต่อใน-app) · [H. แปลงชนิดข้อมูล](#h-แปลงชนิดข้อมูล)

---

## A. Zod schema

### A1. import ชิ้นส่วนสำเร็จรูปจาก `common-schema.js`

```js
// ใช้ทำอะไร: ดึงตัวตรวจที่ template เตรียมไว้มาประกอบ ไม่ต้องเขียน regex เอง
import { z } from 'zod'
import {
  idSchema,          // id/FK -> ได้ BigInt
  text,              // text(max, min=1) -> string ที่ trim แล้ว
  priceSchema,       // string ทศนิยม <= 2 ตำแหน่ง -> Number
  dateSchema,        // 'YYYY-MM-DD' -> Date
  paginationFields,  // { page, limit } จาก query
  booleanQuery,      // 'true'/'false' -> boolean
  nonEmptyPatch,     // ทำ partial + ต้องมีอย่างน้อย 1 field
} from './common-schema.js'
```

### A2. schema สำหรับ body ตอนสร้าง

```js
// ใช้ทำอะไร: ตรวจ body ของ POST
// strictObject = ถ้ามี field เกินที่ประกาศไว้ จะ error 400 (ไม่ตัดทิ้งเงียบ ๆ)
export const createSchema = z.strictObject({
  name: text(100),               // บังคับ ต้องไม่ว่าง ยาวไม่เกิน 100
  price: priceSchema,            // บังคับ ต้องเป็น string เช่น "100.50"
  relatedId: idSchema,           // FK ที่ต้องมี
  note: text(255).optional(),    // ไม่ส่งมาก็ได้ (undefined)
  releasedAt: dateSchema.nullable().optional(),  // ส่ง null หรือไม่ส่งก็ได้
})
// ระวัง: field ที่ spec บอกว่า "บังคับ" ห้ามใส่ .optional()
```

### A3. schema สำหรับ body ตอนแก้ไข

```js
// ใช้ทำอะไร: PATCH / PUT แบบส่งบางส่วน ทุก field กลายเป็น optional และต้องส่งอย่างน้อย 1 อัน
export const updateSchema = nonEmptyPatch(createSchema)

// ถ้า spec ให้ PUT ต้องส่งครบทุก field ใช้ createSchema ตรง ๆ แทน
```

### A4. schema สำหรับ query (กรอง + แบ่งหน้า)

```js
// ใช้ทำอะไร: ตรวจ ?page=&limit=&name=&relatedId= ของ GET list
// ต้องใส่ ...paginationFields ไม่งั้น strictObject จะ 400 เมื่อมี ?page=
export const listQuerySchema = z.strictObject({
  ...paginationFields,              // page (default 1), limit (default 10, 1-50)
  name: text(50).optional(),        // ค้นหาด้วยชื่อ
  relatedId: idSchema.optional(),   // กรองด้วย FK
  active: booleanQuery.optional(),  // ?active=true|false -> boolean
})
// ระวัง: ถ้า spec กำหนดช่วงของ limit ต่างจาก 1-50 ให้ดูที่ positiveQueryInteger ใน common-schema.js
```

### A5. ตรวจข้ามฟิลด์ด้วย refine

```js
// ใช้ทำอะไร: เงื่อนไขที่ต้องดูหลาย field พร้อมกัน เช่น min/max ต้องมาคู่กัน
// ต้องต่อท้ายหลังจากรวม field ครบแล้วเท่านั้น (หลัง refine ใช้ .extend() ไม่ได้)
const withRange = baseQuerySchema.refine(
  q => (q.minPrice !== undefined) === (q.maxPrice !== undefined),   // true = ผ่าน
  { message: 'Provide both minPrice and maxPrice, or neither', path: ['minPrice'] },
)
```

### A6. schema สำหรับ params

```js
// ใช้ทำอะไร: ตรวจ :id ใน URL (มีให้แล้วใน common-schema.js ไม่ต้องเขียนใหม่)
import { idParamsSchema } from './common-schema.js'   // { id } -> BigInt

// ถ้ามี 2 params เช่น /authors/:authorId/books/:bookId
const twoParams = z.strictObject({ authorId: idSchema, bookId: idSchema })
```

---

## B. ต่อ validate เข้า route

### B1. ตรวจหลายตำแหน่งพร้อมกัน

```js
// ใช้ทำอะไร: validate รับ object ที่ระบุว่าจะตรวจตำแหน่งไหนบ้าง
// ใส่เฉพาะที่ route นั้นต้องใช้ key ที่ไม่ใส่จะถูกตัดทิ้งและจะไม่มีใน res.locals.input
validate({ params: idParamsSchema })                        // GET /:id, DELETE /:id
validate({ query: listQuerySchema })                        // GET list
validate({ body: createSchema })                            // POST
validate({ params: idParamsSchema, body: updateSchema })    // PUT/PATCH /:id
```

### B2. อ่านค่าที่ตรวจแล้ว

```js
// ใช้ทำอะไร: ค่าที่ผ่าน Zod แล้ว (แปลงชนิดแล้ว) อยู่ใน res.locals.input ไม่ใช่ req.body/req.query
const { id } = res.locals.input.params          // BigInt
const body = res.locals.input.body              // object ที่ transform แล้ว
const { page, limit, ...filters } = res.locals.input.query   // แยก page/limit ออกจากตัวกรอง
```

### B3. บังคับ Content-Type เป็น JSON

```js
// ใช้ทำอะไร: ตอบ 415 ถ้า client ไม่ได้ส่งเป็น application/json
// วางก่อน validate ใช้เฉพาะ POST/PUT/PATCH (ห้ามใส่กับ GET/DELETE เพราะจะโดน 415)
router.post('/', requireJson, validate({ body: createSchema }), handler)
```

### B4. รูปแบบ try/catch ที่ใช้ใน handler

```js
// ใช้ทำอะไร: ส่ง error ไปให้ errorHandler ส่วนกลาง (ปลอดภัยทั้ง Express 4 และ 5)
async (req, res, next) => {
  try {
    // ... เรียก service / apiResponse
  } catch (err) {
    next(err)
  }
}
```

---

## C. Prisma อ่านข้อมูล

### C1. อ่านตัวเดียวด้วย id

```js
// ใช้ทำอะไร: ดึงแถวเดียว (id/unique เท่านั้น)
const item = await prisma.MODEL.findUnique({ where: { id } })
// findUnique ไม่เจอจะคืน null ไม่ throw ต้องเช็กเองแล้วโยน 404 (ดู E1)
```

### C2. แบ่งหน้า

```js
// ใช้ทำอะไร: ดึงทีละหน้า
// skip = ข้ามกี่รายการ, take = เอากี่รายการ
const skip = (page - 1) * limit       // page 1 -> 0, page 2 -> limit, ...
const take = limit
// totalPages = Math.ceil(total / limit)  (apiResponse คำนวณให้แล้ว)
```

### C3. สร้าง `where` แบบไดนามิก

```js
// ใช้ทำอะไร: ใส่เงื่อนไขเฉพาะ field ที่ client ส่งมา
const where = {}
if (name !== undefined) where.name = { contains: name }       // ชื่อมีคำนี้ (MySQL ไม่สนตัวพิมพ์เล็กใหญ่)
if (relatedId !== undefined) where.relatedId = relatedId      // เท่ากับ
if (active !== undefined) where.active = active
// ระวัง: เช็กด้วย !== undefined ไม่ใช่ if (x) เพราะค่า 0 / false จะถูกข้าม
```

### C4. ช่วงค่า (ราคา, วันที่)

```js
// ใช้ทำอะไร: กรองช่วง min-max
if (minPrice !== undefined && maxPrice !== undefined) {
  where.price = { gte: minPrice, lte: maxPrice }   // gte = >=, lte = <=
}
// gt = >, lt = <  (ถ้า spec บอกไม่รวมขอบ)
```

### C5. ค้นหาหลาย field (OR)

```js
// ใช้ทำอะไร: ตรง field ใด field หนึ่งก็ได้
where.OR = [
  { name: { contains: q } },
  { description: { contains: q } },
]
// ถ้ามี where.OR อยู่แล้วหลายที่ ให้รวมด้วย AND: [ {OR: [...]}, {OR: [...]} ]
```

### C6. ดึงรายการ + จำนวนทั้งหมดพร้อมกัน

```js
// ใช้ทำอะไร: ได้ items และ total ในครั้งเดียว ($transaction ส่งผลกลับเป็น array ตามลำดับ)
const [items, total] = await prisma.$transaction([
  prisma.MODEL.findMany({ where, skip, take, orderBy: { id: 'asc' } }),
  prisma.MODEL.count({ where }),      // ต้องใช้ where เดียวกับ findMany ไม่งั้น total ผิด
])
```

### C7. เรียงลำดับ

```js
// ใช้ทำอะไร: กำหนดลำดับผลลัพธ์ (ใส่เสมอเพื่อให้ผลคงที่)
orderBy: { id: 'asc' }                                   // เรียงตาม field เดียว
orderBy: [{ price: 'desc' }, { name: 'asc' }]            // หลายเงื่อนไข
orderBy: { relationName: { name: 'asc' } }               // เรียงตาม field ของ relation
```

### C8. ดึงข้อมูล relation มาด้วย (include)

```js
// ใช้ทำอะไร: ได้ field ของตัวเองครบ + ข้อมูลของ relation
include: { relationName: true }
include: { relationName: { select: { id: true, name: true } } }   // เอาเฉพาะบาง field ของ relation
include: { _count: { select: { children: true } } }               // นับจำนวนลูก
```

### C9. เลือกเฉพาะบาง field (select)

```js
// ใช้ทำอะไร: ตอบเฉพาะ field ที่ spec ต้องการ
select: { id: true, name: true, relationName: { select: { name: true } } }
// ระวัง: ห้ามใช้ include กับ select ใน level เดียวกัน
```

### C10. กรองผ่าน relation

```js
// ใช้ทำอะไร: เลือกแถวแม่โดยดูเงื่อนไขของลูก
where: { children: { some: { price: { gt: 100 } } } }    // มีลูกอย่างน้อย 1 ตัวที่ตรง
where: { children: { every: { price: { gt: 100 } } } }   // ลูกทุกตัวตรง
where: { children: { none: {} } }                        // ไม่มีลูกเลย

// เลือกแถวลูกโดยดูเงื่อนไขของแม่
where: { parent: { name: 'xxx' } }
```

### C11. กรองข้อมูลภายใน relation ที่ include มา

```js
// ใช้ทำอะไร: include เฉพาะลูกที่ตรงเงื่อนไข / เรียง / จำกัดจำนวน
include: {
  children: {
    where: { active: true },
    orderBy: { id: 'asc' },
    take: 5,
  },
}
```

---

## D. Prisma เขียนข้อมูล

### D1. สร้าง

```js
// ใช้ทำอะไร: เพิ่มแถวใหม่ คืนแถวที่สร้าง (มี id ที่ DB สร้างให้)
const created = await prisma.MODEL.create({ data })
// ค่า unique ซ้ำ -> P2002 (409), FK ไม่มีอยู่จริง -> P2003 (409) แปลงให้อัตโนมัติโดย errorHandler
```

### D2. สร้างพร้อมเชื่อม relation แบบ connect

```js
// ใช้ทำอะไร: เชื่อมกับแถวที่มีอยู่แล้ว (อีกวิธีแทนการใส่ relatedId ตรง ๆ)
data: { name, relation: { connect: { id: relatedId } } }
// ระวัง: ห้ามใส่ relatedId ตรง ๆ กับ relation: {connect} ในข้อมูลชุดเดียวกัน
// หาแถวที่จะ connect ไม่เจอ -> P2025 (404)
```

### D3. แก้ไข

```js
// ใช้ทำอะไร: แก้ field ที่ส่งมา คืนแถวหลังแก้
const updated = await prisma.MODEL.update({ where: { id }, data })
// ไม่เจอ id -> P2025 (404) อัตโนมัติ ไม่ต้องเช็ก null เอง
```

### D4. ลบ

```js
// ใช้ทำอะไร: ลบแถว คืนแถวที่ถูกลบ
await prisma.MODEL.delete({ where: { id } })
// ไม่เจอ -> P2025 (404) / ยังมีลูกอ้างอิงอยู่ (ไม่ได้ตั้ง Cascade) -> P2003 (409)
```

### D5. เพิ่ม/ลบความสัมพันธ์ Many-to-Many

```js
// ใช้ทำอะไร: จัดการตารางกลางผ่าน relation
data: { items: { connect: [{ id: a }, { id: b }] } }       // เพิ่ม
data: { items: { disconnect: [{ id: a }] } }               // เอาออก
data: { items: { set: [{ id: c }] } }                      // แทนที่ทั้งหมด
```

### D6. ทำหลายอย่างพร้อมกัน (ต้องสำเร็จทั้งหมดหรือไม่สำเร็จเลย)

```js
// ใช้ทำอะไร: ถ้าขั้นใดพัง ทุกอย่างถูกย้อนกลับ
await prisma.$transaction(async (tx) => {
  const a = await tx.MODEL_A.create({ data: ... })
  await tx.MODEL_B.update({ where: { id: ... }, data: ... })   // ใช้ tx แทน prisma ข้างใน
})
```

---

## E. Error

### E1. ไม่เจอข้อมูล -> 404

```js
// ใช้ทำอะไร: findUnique/findFirst คืน null ต้องโยน error เอง
import { AppError } from '../middlewares/error-handler.js'

if (!item) throw new AppError(404, 'MODEL not found')   // ข้อความเปลี่ยนตาม spec
```

### E2. โยน error อื่น ๆ ตาม status

```js
// ใช้ทำอะไร: เงื่อนไขธุรกิจที่ Prisma/Zod ไม่ได้ดักให้
throw new AppError(400, 'message')    // ข้อมูลไม่ถูกต้อง -> code: BAD_REQUEST
throw new AppError(409, 'message')    // ขัดแย้ง          -> code: CONFLICT
throw new AppError(422, 'message')    // ตรวจไม่ผ่านเชิง logic (ถ้า spec ใช้)
// ข้อควรระวัง: statusCode ต้องเป็นรหัสที่ http-status รู้จัก ไม่งั้น AppError จะ error ตอนสร้าง
```

### E3. ตารางจับคู่อัตโนมัติ (errorHandler จัดการให้ ไม่ต้องเขียนเอง)

```js
// P2002 -> 409 UNIQUE_CONFLICT     ค่า unique ซ้ำ
// P2003 -> 409 RELATION_CONFLICT   FK ผิด / ลบแม่ที่ยังมีลูก
// P2025 -> 404 NOT_FOUND           update/delete หาแถวไม่เจอ
// อื่น ๆ -> 500 INTERNAL_SERVER_ERROR
```

---

## F. Response

### F1. ตอบสำเร็จทั่วไป

```js
// ใช้ทำอะไร: { success: true, data }  (status 200)
return apiResponse(res, data)
```

### F2. ตอบหลังสร้าง

```js
// ใช้ทำอะไร: status 201 (พารามิเตอร์ที่ 3 เป็น pagination ใส่ null)
return apiResponse(res, created, null, 201)
```

### F3. ตอบแบบแบ่งหน้า

```js
// ใช้ทำอะไร: ใส่ pagination ลงใน response
// apiResponse ต้องการ key ชื่อ size (ไม่ใช่ limit) และ totalItems (ไม่ใช่ total)
return apiResponse(res, items, { size: limit, page, totalItems: total })
```

### F4. ตอบ 204 ไม่มี body

```js
// ใช้ทำอะไร: DELETE ที่ spec ให้ตอบไม่มีข้อมูล (apiResponse ส่ง JSON เสมอ จึงใช้ไม่ได้)
return res.status(204).end()
```

---

## G. ต่อใน app

### G1. ต่อ route และ error handler

```js
// ใช้ทำอะไร: ลงทะเบียน route และจุดรวมจัดการ error
// ลำดับสำคัญ: routes -> 404 -> errorHandler (อยู่ก่อน app.listen)
import xxxRouter from './routes/xxx-route.js'
import { errorHandler, AppError } from './middlewares/error-handler.js'

app.use('/api/xxx', xxxRouter)                                   // path ตาม spec
app.use((req, res, next) => next(new AppError(404, 'Route not found')))
app.use(errorHandler)
```

---

## H. แปลงชนิดข้อมูล

### H1. id เป็น BigInt แต่ schema เป็น Int

```js
// ใช้ทำอะไร: idSchema ให้ BigInt แต่ถ้า id ใน schema.prisma เป็น Int Prisma จะไม่รับ BigInt
where: { id: Number(id) }
data: { ...body, relatedId: Number(body.relatedId) }    // FK ก็ต้องแปลงเหมือนกัน
// ถ้า schema เป็น BigInt อยู่แล้ว ไม่ต้องแปลง
```

### H2. Decimal เป็น number ใน JSON

```js
// ใช้ทำอะไร: Prisma คืน Decimal เป็น string ใน JSON ถ้า spec ต้องการเป็นตัวเลข
const mapped = items.map(i => ({ ...i, price: Number(i.price) }))
```

### H3. วันที่เป็นข้อความ `YYYY-MM-DD`

```js
// ใช้ทำอะไร: Date ตอบเป็น ISO เต็ม ถ้า spec ต้องการเฉพาะวันที่
releaseDate: i.releaseDate ? i.releaseDate.toISOString().slice(0, 10) : null
```

---

## ลำดับที่ควรพิมพ์ในห้องสอบ

1. G1 ต่อ errorHandler + 404 ก่อน (ครั้งเดียว ใช้กับทุก route)
2. อ่าน spec ของ endpoint หนึ่งอัน → เลือกชิ้นจาก A (schema) → C/D (Prisma) → B/F (route/response)
3. รัน test หลังทำเสร็จทีละ endpoint แล้วอ่านข้อความที่ fail
4. ตรวจ H1 ทันทีที่เจอ error เรื่องชนิดของ id
