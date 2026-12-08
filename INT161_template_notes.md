# INT161 โน้ตฉบับตรงกับ Project Template จริง

> ปรับจากไฟล์ที่แจกมา: `prisma-client.js`, `validate.js`, `common-schema.js`, `sample-zod-schema.js`,
> `api-response.js`, `error-handler.js`, `sample-route.js`, `example-service.js`, `app-for-XXXX.js`
>
> **ใช้ยังไง:** เปิดข้าง ๆ แล้ว **พิมพ์เอง** ตาม spec ข้อสอบ (มี Engine ตรวจพฤติกรรมการวางโค้ด)
> ตัวอย่างในไฟล์นี้ใช้โดเมนสมมติ `Book` / `Author` ต้องเปลี่ยนเป็นชื่อ model/field ตามข้อสอบ
> **spec ข้อสอบมาก่อนโน้ตนี้เสมอ** (ชื่อ field, status code, รูปแบบ response)

---

## 0. Checklist ตอนเริ่มสอบ (เรียงตามลำดับ)

- [ ] เปิด `package.json` → ดูชื่อ script (`dev` / `start` / `test`) และเวอร์ชัน **express** (4 หรือ 5), **zod**, **prisma**
- [ ] เปิด `.env` → `DB_NAME` ต้องเป็น `int161_exam_db` (ดูตัวแปร `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` ให้ครบ)
- [ ] `npm install`
- [ ] เปิด `prisma/schema.prisma` → ดูชื่อ model, ชนิดของ `id` (**`BigInt` หรือ `Int`** สำคัญมาก ดูหัวข้อ 6.1), relation, ฟิลด์ที่ `@unique`
- [ ] **สร้าง Prisma Client ก่อน** ไม่งั้น import ใน `prisma-client.js` จะพัง (ไฟล์ `../generated/prisma/client.ts` ยังไม่มีในโฟลเดอร์)
  - โปรเจกต์มีไฟล์ `prisma7.config.ts` (ไม่ใช่ชื่อมาตรฐาน `prisma.config.ts`) → คำสั่งอาจต้องมี `--config prisma7.config.ts` ให้ดูที่ scripts ใน `package.json` ก่อน
  - ตัวอย่าง: `npx prisma generate --config prisma7.config.ts` (ถ้า error ลองไม่ใส่ `--config`)
- [ ] ถ้า schema ว่าง/ไม่ตรง DB: `npx prisma db pull` แล้ว generate อีกรอบ
- [ ] รัน server: `node src/app-for-XXXX.js` (หรือตาม script) ต้องขึ้นข้อความ listening on port 3000
- [ ] รัน test ครั้งแรกเพื่อดูว่าตอนนี้ fail กี่ข้อ (จะได้รู้ว่าต้องทำอะไรบ้าง)
- [ ] **อย่าเปลี่ยนชื่อไฟล์ `app-for-XXXX.js`** (test/script อาจอ้างถึงชื่อนี้)

---

## 1. แผนที่โปรเจกต์และการไหลของข้อมูล

```
src/
├─ app-for-XXXX.js          ประกอบ express app (ต่อ routes + error handler ที่นี่)
├─ configs/prisma-client.js export `prisma` (PrismaClient + MariaDB adapter) ใช้ของเดิม ห้ามเขียนใหม่
├─ middlewares/
│   ├─ validate.js          validate({params, query, body}) + requireJson
│   └─ error-handler.js     AppError + errorHandler
├─ schemas/
│   ├─ common-schema.js     ชิ้นส่วน Zod สำเร็จรูป (idSchema, text, priceSchema, paginationFields ...)
│   └─ sample-zod-schema.js ตัวอย่างการประกอบ schema ของโดเมนหนึ่ง
├─ routes/
│   ├─ api-response.js      apiResponse(...) ตอบ JSON รูปแบบมาตรฐาน
│   └─ sample-route.js      โครง route เปล่า
└─ services/example-service.js  โครงฟังก์ชันเปล่า 5 ตัว (ที่คุยกับ Prisma)
```

```
request
  → express.json()
  → router: validate({ params?, query?, body? })
        ├─ ไม่ผ่าน → ตอบ 400 ทันที (ไม่เข้า errorHandler)
        └─ ผ่าน → เก็บผลไว้ที่ res.locals.input
  → handler: อ่าน res.locals.input → เรียก service (Prisma)
        ├─ throw error (AppError / Prisma error) → next(err) → errorHandler
        └─ สำเร็จ → apiResponse(res, data, pagination?, status?)
```

**หัวใจ 3 ข้อ**
1. ข้อมูลที่ตรวจแล้วอยู่ที่ `res.locals.input.params / .query / .body` (**ไม่ใช่** `req.body`)
2. ถ้าไม่เจอข้อมูล ให้ `throw new AppError(404, '...')` ส่วน update/delete ที่หาไม่เจอ Prisma จะ throw `P2025` ให้เอง
3. ตอบสำเร็จด้วย `apiResponse(...)` เสมอ อย่าใช้ `res.json` เอง (ยกเว้น 204)

---

## 2. อ่านแต่ละไฟล์ของ template

### 2.1 `prisma-client.js`

```js
import { PrismaMariaDb } from '@prisma/adapter-mariadb'
import { PrismaClient } from '../generated/prisma/client.ts'   // client ที่ generate ออกมาเอง
export const prisma = new PrismaClient({ adapter })
```

- ใช้งาน: `import { prisma } from '../configs/prisma-client.js'` (service ทำไว้แล้ว)
- Prisma 7: client ไม่ได้มาจาก `@prisma/client` แต่มาจากโฟลเดอร์ generated ดังนั้น **ต้อง generate ทุกครั้งที่ schema เปลี่ยน**
- ไฟล์นี้ ตัวอย่างโค้ดเช็ก error แบบ `instanceof Prisma.PrismaClientKnownRequestError` ที่ผมเคยเขียนในโน้ตก่อนหน้า **ไม่ต้องใช้** เพราะ `errorHandler` ของ template เช็กจาก `err.code` อยู่แล้ว

### 2.2 `validate.js`

```js
validate({ params: ..., query: ..., body: ... })   // ใส่เฉพาะตำแหน่งที่ route นั้นต้องการ
```

- ข้างในสร้าง `z.object(locations)` แล้วตรวจ `{ body, params, query }` ของ request
- ⚠️ **key ที่ไม่ได้ใส่จะถูกตัดทิ้ง** เช่น `validate({ params })` แล้วจะไม่มี `res.locals.input.body` (ถ้าต้องใช้ body ต้องใส่ `body:` ด้วย)
- ไม่ผ่าน → ตอบ **400** ด้วยรูปแบบนี้ (ไม่ผ่าน errorHandler):

```json
{
  "success": false,
  "code": "VALIDATION_FAILED",
  "errors": [ { "field": "body.name", "message": "..." } ]
}
```

  `field` มี prefix ตำแหน่ง (`body.` / `params.` / `query.`) ถ้า spec กำหนด format แบบอื่น ให้ถามหรือแก้ตาม spec
- ผ่าน → `res.locals.input = { body, params, query }` (เป็นค่าที่ **แปลงชนิดแล้ว** เช่น id เป็น BigInt)
- `requireJson`: คืน 415 ถ้า Content-Type ไม่ใช่ JSON ใช้กับ POST/PUT เท่านั้น **ห้ามใส่กับ GET/DELETE**

### 2.3 `common-schema.js` (ชิ้นส่วนสำเร็จรูป)

| ตัวแปร | รับอะไร | ผลลัพธ์ |
|---|---|---|
| `idSchema` | string เลขจำนวนเต็มบวก (`"5"`, ไม่ขึ้นต้นด้วย 0) หรือ number จำนวนเต็มบวก | **BigInt** |
| `idParamsSchema` | `{ id }` ด้วย `idSchema` (strict) | `{ id: BigInt }` |
| `text(max, min=1)` | string ที่ trim แล้ว ยาว min..max | string |
| `capitalText` | ตัวพิมพ์ใหญ่ A-Z 3 ตัว (เช่น รหัสสกุลเงิน) | string |
| `priceSchema` | **string** ทศนิยม ≤ 2 ตำแหน่ง ช่วง 0–99999999.99 เช่น `"15000.50"` | **Number** |
| `dateSchema` | string รูปแบบ `YYYY-MM-DD` ปี 2000 ถึงปีปัจจุบัน | **Date** (UTC เที่ยงคืน) |
| `paginationFields` | `{ page, limit }` จาก query string (string จำนวนเต็มบวก) | `page` default 1 (≤ 1,000,000), `limit` default 10 (1–50) |
| `booleanQuery` | `'true'` หรือ `'false'` | boolean |
| `nonEmptyPatch(schema)` | `schema.partial()` + ต้องมีอย่างน้อย 1 field | ใช้กับ PATCH |

> สังเกต: schemas เหล่านี้ **เข้มงวดมาก** ปฏิเสธ `"1.5"` ใน id, `"0"`, `"007"`, ค่าที่มีช่องว่าง, price ที่เป็น number (ต้องเป็น string) ฯลฯ
> เพราะ test น่าจะยิงข้อมูลแปลก ๆ เข้ามา **อย่าเปลี่ยนไปใช้ `z.coerce.number()`** ถ้าไม่จำเป็น

### 2.4 `sample-zod-schema.js` (ดูวิธีประกอบ)

```js
export const productCreateSchema = z.strictObject({      // strictObject = ห้ามมี field แปลกปลอม
  name: text(150),
  brandId: idSchema,
  price: priceSchema,
  stockQuantity: nonNegativeInt.optional(),              // optional = ไม่ส่งก็ได้
  releaseDate: dateSchema.nullable().optional(),         // ส่ง null หรือไม่ส่งก็ได้
})

export const productUpdateSchema = nonEmptyPatch(productCreateSchema)   // PATCH

export const productQuerySchema = z.strictObject({ ... })
  .refine(...)       // ตรวจข้ามฟิลด์ เช่น minPrice/maxPrice ต้องมาคู่กัน
  .transform(...)    // แปลง/สลับค่า เช่น ถ้า min > max ให้สลับกัน
```

ข้อสังเกตสำคัญ:
- ใน sample **query schema ไม่มี `page`/`limit`** ถ้าจะทำ pagination ต้องใส่ `...paginationFields` เอง ไม่งั้น strictObject จะตอบ 400 เมื่อ client ส่ง `?page=2` (ดู 4.1)
- `.refine()` / `.transform()` ที่ต่อท้ายแล้ว **เรียก `.extend()` ต่อไม่ได้** ให้รวม field ทั้งหมดก่อน แล้วค่อยต่อ refine/transform ทีหลัง

### 2.5 `api-response.js`

```js
apiResponse(res, data)                          // 200  { success:true, data }
apiResponse(res, data, null, 201)               // 201  { success:true, data }
apiResponse(res, data, { size, page, totalItems })   // 200 + pagination
```

รูปแบบ pagination ที่ตอบกลับ:

```json
{
  "success": true,
  "data": [ ... ],
  "pagination": { "page": 1, "size": 10, "total": 25, "totalPages": 3,
                  "hasNextPage": false, "hasPrevPage": false },
  "timestamp": "..."
}
```

- ต้องส่ง pagination เป็น `{ size, page, totalItems }` (ชื่อ **`size`** ไม่ใช่ `limit`) ถ้า query ใช้ `limit` ให้แมปเอง: `{ size: limit, page, totalItems: total }`
- ⚠️ `hasNextPage` ในไฟล์เขียนว่า `page >= totalPages` ซึ่งกลับด้านจากปกติ (ปกติมีหน้าถัดไปเมื่อ `page < totalPages`) ดูหัวข้อ 8

### 2.6 `error-handler.js`

- `throw new AppError(404, 'Book not found')` → ตอบ `{ success:false, error:{ code:'NOT_FOUND', message }, timestamp }`
  (`code` สร้างจากชื่อ status เช่น 404 → `NOT_FOUND`, 400 → `BAD_REQUEST`, 409 → `CONFLICT`)
- Prisma error ที่แปลงให้อัตโนมัติ:

| รหัส | เกิดเมื่อ | status | code |
|---|---|---|---|
| `P2002` | ค่า `@unique` ซ้ำ (create/update) | 409 | `UNIQUE_CONFLICT` |
| `P2003` | foreign key ไม่ถูกต้อง หรือลบ/แก้แถวที่ยังมีลูกอ้างอิงอยู่ | 409 | `RELATION_CONFLICT` |
| `P2025` | `update`/`delete` หาแถวไม่เจอ | 404 | `NOT_FOUND` |

- error อื่นที่ไม่มี `statusCode` → 500 `INTERNAL_SERVER_ERROR`
- ⚠️ **ต้องต่อเองใน `app-for-XXXX.js`** (ดูหัวข้อ 3)
- ข้อสังเกต: ถ้า client ส่ง JSON พัง body-parser จะ throw error ที่มี `statusCode` 400 แต่ไม่มี `errorCode` → จะได้ status 400 แต่ `code` เป็น `INTERNAL_SERVER_ERROR` ถ้า spec ระบุ code ของเคสนี้ ต้องจัดการเพิ่ม

---

## 3. ต่อ route และ error handler ใน `app-for-XXXX.js`

```js
import bookRouter from './routes/book-route.js'
import { errorHandler, AppError } from './middlewares/error-handler.js'

// ... (app.use(express.json()), json replacer, logger ที่มีอยู่แล้ว ไม่ต้องแตะ)

app.use('/api/books', bookRouter)            // path ตาม spec ข้อสอบ

// 404 สำหรับ route ที่ไม่มี (ถ้า spec ต้องการ JSON)
app.use((req, res, next) => next(new AppError(404, 'Route not found')))

app.use(errorHandler)                        // ท้ายสุดก่อน app.listen

app.listen(3000, ...)
```

- ในไฟล์ template มีบรรทัดคอมเมนต์ `appForId.use("/api/???",yourRoute)` แต่ตัวแปรจริงชื่อ **`app`**
- ลำดับ: `json` → routes → 404 → errorHandler
- `app.set("json replacer", ...)` ที่มีอยู่แล้วแปลง BigInt เป็น string ตอนส่ง JSON (id ที่เป็น BigInt จึงไม่ทำให้พัง)

---

## 4. สูตรสำหรับ resource หนึ่งตัว (ทำทีละขั้น)

ลำดับที่แนะนำ: **Zod schema → service → route → ต่อ app → รัน test**

### 4.1 Zod schema (`schemas/book-schema.js`)

```js
import { z } from 'zod'
import { idSchema, text, priceSchema, paginationFields, nonEmptyPatch } from './common-schema.js'

export const bookCreateSchema = z.strictObject({
  title: text(150),
  authorId: idSchema,
  price: priceSchema,
})

export const bookUpdateSchema = nonEmptyPatch(bookCreateSchema)    // ถ้าเป็น PUT ที่ต้องส่งครบ ใช้ bookCreateSchema

export const bookQuerySchema = z.strictObject({
  ...paginationFields,                  // page, limit  (ต้องใส่ ไม่งั้นส่ง ?page= แล้วโดน 400)
  title: text(50).optional(),
  authorId: idSchema.optional(),
  minPrice: priceSchema.optional(),
  maxPrice: priceSchema.optional(),
})
// ถ้าต้อง .refine()/.transform() ให้ต่อท้ายหลังจากรวม field ครบแล้ว (ดู sample-zod-schema.js)
```

### 4.2 Service (`services/book-service.js`)

```js
import { prisma } from '../configs/prisma-client.js'
import { AppError } from '../middlewares/error-handler.js'

export async function getBook(id) {
  const book = await prisma.book.findUnique({ where: { id }, include: { author: true } })
  if (!book) throw new AppError(404, 'Book not found')      // findUnique คืน null ไม่ throw
  return book
}

export async function createBook(data) {
  return prisma.book.create({ data })           // FK ผิด → P2003 → 409 เอง / unique ซ้ำ → P2002 → 409 เอง
}

export async function updateBook(id, data) {
  return prisma.book.update({ where: { id }, data })      // ไม่เจอ → P2025 → 404 เอง
}

export async function removeBook(id) {
  return prisma.book.delete({ where: { id } })            // ไม่เจอ → P2025 → 404 เอง
}
```

### 4.3 Route (`routes/book-route.js`)

```js
import express from 'express'
import { apiResponse } from './api-response.js'
import { validate, requireJson } from '../middlewares/validate.js'
import { idParamsSchema } from '../schemas/common-schema.js'
import { bookCreateSchema, bookUpdateSchema, bookQuerySchema } from '../schemas/book-schema.js'
import * as bookService from '../services/book-service.js'

const router = express.Router()

router.get('/:id', validate({ params: idParamsSchema }), async (req, res, next) => {
  try {
    const { id } = res.locals.input.params
    return apiResponse(res, await bookService.getBook(id))
  } catch (err) {
    next(err)
  }
})

router.post('/', requireJson, validate({ body: bookCreateSchema }), async (req, res, next) => {
  try {
    const created = await bookService.createBook(res.locals.input.body)
    return apiResponse(res, created, null, 201)
  } catch (err) {
    next(err)
  }
})

router.put('/:id', requireJson,
  validate({ params: idParamsSchema, body: bookUpdateSchema }),     // ใส่ได้หลายตำแหน่งพร้อมกัน
  async (req, res, next) => {
    try {
      const { params, body } = res.locals.input
      return apiResponse(res, await bookService.updateBook(params.id, body))
    } catch (err) {
      next(err)
    }
  })

router.delete('/:id', validate({ params: idParamsSchema }), async (req, res, next) => {
  try {
    await bookService.removeBook(res.locals.input.params.id)
    return res.status(204).end()                 // ถ้า spec ให้ตอบ 200 + ข้อมูล ใช้ apiResponse แทน
  } catch (err) {
    next(err)
  }
})

export default router
```

- `try/catch + next(err)` ใส่ไว้ **ปลอดภัยทั้ง Express 4 และ 5** (Express 5 ส่ง error จาก async handler ให้เองอยู่แล้ว แต่ใส่ไว้ก็ไม่เสียหาย)
- ถ้า route ซ้อนกัน ให้วาง path ที่เฉพาะเจาะจงกว่าก่อน (เช่น `/search` ก่อน `/:id`)

---

## 5. Pagination + Filtering + Relations ในสไตล์ template

### 5.1 service รับ query ที่ผ่าน Zod แล้ว

```js
export async function getAllBooks({ page, limit, title, authorId, minPrice, maxPrice }) {
  const where = {}
  if (title !== undefined) where.title = { contains: title }
  if (authorId !== undefined) where.authorId = authorId             // BigInt ตรงกับ id ใน schema
  if (minPrice !== undefined && maxPrice !== undefined) {
    where.price = { gte: minPrice, lte: maxPrice }
  }

  const [items, total] = await prisma.$transaction([
    prisma.book.findMany({
      where,
      skip: (page - 1) * limit,
      take: limit,
      orderBy: { id: 'asc' },
      include: { author: true },
    }),
    prisma.book.count({ where }),          // ใช้ where เดียวกัน ไม่งั้น total ผิด
  ])
  return { items, total }
}
```

### 5.2 route ส่งต่อให้ `apiResponse`

```js
router.get('/', validate({ query: bookQuerySchema }), async (req, res, next) => {
  try {
    const { page, limit, ...filters } = res.locals.input.query
    const { items, total } = await bookService.getAllBooks({ page, limit, ...filters })
    return apiResponse(res, items, { size: limit, page, totalItems: total })
  } catch (err) {
    next(err)
  }
})
```

### 5.3 กับดักที่ต้องจำ

- `where` ต้องเริ่มจาก `{}` แล้วเติมเฉพาะ field ที่ client ส่งมา เช็กด้วย `!== undefined` (ไม่ใช่ `if (minPrice)` เพราะ `0` เป็น falsy)
- `skip = (page - 1) * limit`, `take = limit`
- `orderBy` ใส่เสมอ เพื่อให้ลำดับคงที่ (test เทียบผลได้)
- ถ้า spec บอกว่าต้องส่งเฉพาะบาง field → ใช้ `select` แทน `include` (ห้ามใช้พร้อมกันใน level เดียว)
- เรียงตาม relation: `orderBy: { author: { name: 'asc' } }`
- กรองผ่านลูก: `where: { books: { some: { price: { gt: 100 } } } }` (`some` / `every` / `none`)
- กรองผ่านแม่: `where: { author: { name: 'Tom' } }`

---

## 6. Prisma 7 + ชนิดข้อมูลที่ต้องระวัง

### 6.1 ชนิดของ `id` (BigInt vs Int): เช็กให้ชัวร์

`idSchema` ของ template แปลงเป็น **BigInt** ใช้ได้ตรง ๆ ถ้าใน `schema.prisma` เป็น `id BigInt`

| ใน `schema.prisma` | ต้องทำ |
|---|---|
| `BigInt` | ส่งค่า BigInt จาก `idSchema` เข้า Prisma ได้เลย |
| `Int` | **ต้องแปลง `Number(id)` ก่อนส่งเข้า Prisma** (ส่ง BigInt ให้ field Int จะ error) ทำที่ service ได้ เช่น `where: { id: Number(id) }` |

ใช้ได้กับ foreign key (`authorId`) ด้วย ในตอน create/filter ต้องแปลงเหมือนกัน

### 6.2 Decimal (ราคา)

- Prisma คืนค่า `Decimal` เป็น **string ใน JSON** (เช่น `"15000.5"`) ถ้า spec หรือ test ต้องการ number ต้องแปลงเอง (`Number(x)`)
- `priceSchema` แปลงเป็น `Number` ก่อนส่งเข้า Prisma ซึ่งรับได้

### 6.3 Date

- `dateSchema` ได้ `Date` ที่เป็น UTC เที่ยงคืน ส่งเข้า `DateTime`/`@db.Date` ได้เลย
- ตอบกลับเป็น ISO string (`2024-05-01T00:00:00.000Z`) ถ้า spec ต้องการ `YYYY-MM-DD` ต้องตัดเอง (`.toISOString().slice(0, 10)`)

### 6.4 ผลลัพธ์เมื่อไม่เจอข้อมูล

| คำสั่ง | ไม่เจอแล้ว |
|---|---|
| `findUnique` / `findFirst` | คืน `null` → **ต้องเช็กแล้ว `throw new AppError(404, ...)` เอง** |
| `findMany` | คืน `[]` (ไม่ error) |
| `update` / `delete` | throw `P2025` → errorHandler ตอบ 404 ให้ |

### 6.5 สร้าง/แก้ข้อมูลที่มี relation

```js
// แบบ FK ตรง ๆ (ง่ายสุด ใช้กับ body ที่มี authorId)
prisma.book.create({ data: { title, price, authorId } })

// แบบ connect (อย่าปนกับ authorId ใน data เดียวกัน)
prisma.book.create({ data: { title, price, author: { connect: { id: authorId } } } })
```

- FK ผิด: แบบ FK ตรง → `P2003` (409) / แบบ `connect` → `P2025` (404)
- ลบแม่ที่ยังมีลูก (ถ้าไม่ได้ตั้ง `onDelete: Cascade`) → `P2003` (409)

---

## 7. ตาราง: สถานการณ์ → ผลที่จะได้

| สถานการณ์ | เกิดที่ไหน | Status | `code` |
|---|---|---|---|
| id เป็น `abc`, `0`, `-1`, `1.5`, ยาวเกิน | `validate` | 400 | `VALIDATION_FAILED` (อยู่ระดับบนสุด ไม่ใช่ใน `error`) |
| body ขาด field / มี field แปลกปลอม (strictObject) | `validate` | 400 | `VALIDATION_FAILED` |
| query มี key ที่ไม่รู้จัก (strictObject) | `validate` | 400 | `VALIDATION_FAILED` |
| `page=0`, `limit=51`, `limit=abc` | `validate` | 400 | `VALIDATION_FAILED` |
| Content-Type ไม่ใช่ JSON (ถ้าใช้ `requireJson`) | `requireJson` | 415 | `UNSUPPORTED_MEDIA_TYPE` |
| `findUnique` ไม่เจอแล้ว `throw AppError(404)` | service | 404 | `NOT_FOUND` |
| `update`/`delete` ไม่เจอ | Prisma `P2025` | 404 | `NOT_FOUND` |
| ค่า unique ซ้ำ | Prisma `P2002` | 409 | `UNIQUE_CONFLICT` |
| FK ไม่ถูกต้อง / ลบแม่ที่ยังมีลูก | Prisma `P2003` | 409 | `RELATION_CONFLICT` |
| route ไม่มี | (ต้องเพิ่มเอง ดูข้อ 3) | 404 | `NOT_FOUND` |
| อื่น ๆ | errorHandler | 500 | `INTERNAL_SERVER_ERROR` |

---

## 8. จุดสังเกตและกับดักของ template (ตรวจกับ spec / ถามใน Channel General)

| เรื่อง | รายละเอียด | ทำอย่างไร |
|---|---|---|
| `hasNextPage` | ใน `api-response.js` เขียน `page >= totalPages` (กลับด้านจากปกติ) | เทียบกับ spec/test ถ้า spec ระบุพฤติกรรมไว้ ให้ทำตาม spec ถ้าไม่แน่ใจ **ถามอาจารย์ใน Channel General** ก่อนแก้ |
| `limit` vs `size` | query ใช้ `limit` แต่ `apiResponse` รับ `size` | แมปเอง `{ size: limit, ... }` |
| query ไม่มี page/limit | `sample-zod-schema.js` ไม่ใส่ `paginationFields` | ใส่ `...paginationFields` ก่อน `.refine()` |
| `priceSchema` | รับเฉพาะ **string** | ถ้า test ส่ง price เป็น number จะโดน 400 → เทียบกับ spec |
| ข้อมูลใน `validate` | ใช้ `res.locals.input` | อย่าอ่าน `req.body` ต่อ |
| ลืมต่อ `errorHandler` | ไม่ได้ต่อไว้ให้ | ต่อเองท้ายสุด |
| 204 | `apiResponse` ส่ง JSON เสมอ | DELETE ที่ต้อง 204 ใช้ `res.status(204).end()` |
| `requireJson` | คืน 415 ถ้าไม่มี body JSON | ใช้แค่ POST/PUT/PATCH |
| รูปแบบ error 2 แบบ | validate ตอบ `{ success, code, errors }` / errorHandler ตอบ `{ success, error:{code,message}, timestamp }` | ถ้า spec ให้รูปแบบเดียว ต้องแก้ให้ตรง |
| JSON พัง | status 400 แต่ `code` เป็น `INTERNAL_SERVER_ERROR` | ถ้า spec กำหนด ต้องเพิ่มการจัดการ |
| `import ...client.ts` | `prisma-client.js` import ไฟล์ `.ts` | อย่าแก้ ถ้า error ให้เช็กว่า generate แล้วหรือยัง และดูเวอร์ชัน Node |

---

## 9. Zod 4 ที่ใช้ใน template (สรุปสั้น)

```js
z.strictObject({...})           // ห้ามมี key เกิน
z.object({...})                 // key เกินถูกตัดทิ้งเงียบ ๆ
z.iso.date()                    // 'YYYY-MM-DD'
schema.optional()               // ไม่ส่งได้ (undefined)
schema.nullable()               // ส่ง null ได้
schema.default(10)              // ไม่ส่ง → ใช้ค่า default
schema.transform(fn)            // แปลงค่า (เช่น string → BigInt)
schema.pipe(otherSchema)        // ส่งผลต่อให้ schema อื่นตรวจต่อ
schema.refine(fn, msg)          // ตรวจเงื่อนไขเพิ่ม
schema.partial()                // ทุก field optional
```

- `err.issues` = รายการปัญหา (`path`, `message`) ใช้ใน `validate.js` อยู่แล้ว
- ลำดับ: **รวม field ให้ครบก่อน** → แล้วค่อย `.refine()` / `.transform()` (หลังจากนั้นเรียก `.extend()` / `.pick()` ไม่ได้)
- ใช้ `safeParseAsync` ใน `validate.js` อยู่แล้ว ไม่ต้องเรียก `parse` เอง

---

## 10. Debug เร็ว

| อาการ | ลองเช็ก |
|---|---|
| server ไม่ขึ้น: `Cannot find module '../generated/prisma/client.ts'` | ยังไม่ได้ generate (ดู checklist ข้อ 0) |
| `prisma.xxx is undefined` | ชื่อ model ไม่ตรง (ดูตัวพิมพ์เล็ก/ใหญ่ใน `schema.prisma`: model `Book` → `prisma.book`) |
| `Unknown argument` / `Unknown field` | ชื่อ field ไม่ตรง schema หรือยังไม่ generate หลังแก้ schema |
| Prisma error เรื่องชนิดของ id | id เป็น BigInt แต่ schema เป็น Int → แปลง `Number(id)` (หัวข้อ 6.1) |
| `Do not know how to serialize a BigInt` | ส่ง BigInt ออกนอก `apiResponse`/`res.json` ที่ไม่ผ่าน json replacer หรือมี BigInt ใน field ที่ซ้อนลึก |
| ตอบ 400 ทั้งที่ข้อมูลดูถูก | ดู `errors[].field/message` ใน response ส่วนใหญ่คือ strictObject (key เกิน), price เป็น number, id มีรูปแบบแปลก |
| `res.locals.input.body` เป็น undefined | ลืมใส่ `body:` ใน `validate({...})` |
| ได้ HTML 404 แทน JSON | ยังไม่ได้เพิ่ม 404 handler (ข้อ 3) |
| error handler ไม่ทำงาน | ยังไม่ได้ `app.use(errorHandler)` หรือวางไว้ก่อน routes |
| `total` ไม่ตรงกับ filter | `count()` ไม่ได้ใส่ `where` เดียวกับ `findMany` |
| แก้โค้ดแล้วผลไม่เปลี่ยน | server ยังไม่ restart |
| test fail | อ่านข้อความ test ว่าคาดหวัง status/code/field อะไร เทียบกับที่เราตอบจริง (ยิงด้วย curl/Postman ดู) |

---

## 11. ลำดับทำข้อสอบ (ย่อ)

1. อ่าน spec ทั้งหมดก่อน จดว่ามีกี่ endpoint, status code, รูปแบบ response
2. ทำ checklist หัวข้อ 0 ให้ server ขึ้นและ test รันได้
3. ต่อ `errorHandler` + 404 ใน app ก่อน (ต่อครั้งเดียว ใช้ได้ทุก route)
4. ทำทีละ endpoint: **schema → service → route → รัน test**
5. เริ่มจากง่ายสุด (GET by id) แล้วค่อยไป list (pagination/filter) และ POST/PUT/DELETE
6. จบแต่ละ endpoint รัน test ทันที อ่าน case ที่ fail แล้วแก้
7. เหลือเวลาเก็บ edge case: id แปลก ๆ, body ว่าง, query เกิน, FK ผิด, ค่า unique ซ้ำ

---

## 12. คำถามที่ควรถามใน Channel General (ถามเฉพาะเรื่องที่ spec ไม่ชัด)

- `hasNextPage` ใน `api-response.js` ตั้งใจให้เป็นแบบนี้หรือไม่ / test ตรวจ field นี้ไหม
- แก้ไฟล์ใน `middlewares/` และ `routes/api-response.js` ได้หรือไม่ (เทียบกับ "เพิ่ม/ลด module ได้")
- DELETE ต้องตอบ 204 หรือ 200 พร้อมข้อมูล
- ถ้า route ที่ไม่มีอยู่ ต้องตอบ 404 เป็น JSON หรือไม่
