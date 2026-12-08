# INT161 ชุดทดสอบ endpoint + ใบสรุปจุดที่พลาดบ่อย

> ส่วนที่ 1: คำสั่งยิง API เองเพื่อดู response จริง เทียบกับ spec โดยไม่ต้องรอรัน test ทั้งชุด
> ส่วนที่ 2: ใบสรุป 1 หน้า (เติมจุดที่คุณพลาดตอนซ้อมลงไปเองด้วย)
>
> เปลี่ยน `/api/xxx` เป็น path ตาม spec และชื่อ field ใน body ตามโจทย์

---

# ส่วนที่ 1: ทดสอบ endpoint เอง

## 1.1 เตรียมตัว

- รัน server ค้างไว้ในเทอร์มินัลหนึ่งอัน แล้วเปิดเทอร์มินัลใหม่อีกอันสำหรับยิง
- base URL: `http://localhost:3000`
- ⚠️ **บน Windows PowerShell ให้พิมพ์ `curl.exe` (มี .exe)** เพราะ `curl` เฉย ๆ เป็น alias ของคำสั่งอื่นที่ใช้ไม่เหมือนกัน
- ⚠️ การใส่ JSON ตรง ๆ ในบรรทัดคำสั่งมีปัญหาเรื่องเครื่องหมายคำพูดบน Windows ให้ **เขียน JSON ลงไฟล์แล้วส่งด้วย `-d @ไฟล์`** (ง่ายและพลาดน้อยที่สุด)
- แฟลกที่ใช้: `-i` แสดง status + header, `-X` ระบุ method, `-H` ใส่ header, `-d` ส่ง body

ตัวอย่างไฟล์ body (บันทึกเป็น `ok.json` ในโฟลเดอร์ที่เปิดเทอร์มินัลอยู่):

```json
{ "name": "test item", "price": "100.50", "relatedId": 1 }
```

## 1.2 GET list: ปกติและ pagination

```bash
# ใช้ทำอะไร: ดูว่าตอบ 200 และรูปแบบ { success, data, pagination } ตรง spec ไหม
curl.exe -i "http://localhost:3000/api/xxx"

# หน้า 2 ขนาดหน้า 5 (เช็กว่า skip/take ถูก และ totalPages คำนวณถูก)
curl.exe -i "http://localhost:3000/api/xxx?page=2&limit=5"

# เลยจำนวนหน้าทั้งหมด (ควรได้ data ว่าง [] และ status ตาม spec ไม่ควร 500)
curl.exe -i "http://localhost:3000/api/xxx?page=999999"
```

## 1.3 GET list: ตัวกรอง

```bash
# กรองด้วยชื่อ / FK / ช่วงราคา (ใส่ชื่อ query ตาม spec)
curl.exe -i "http://localhost:3000/api/xxx?name=abc"
curl.exe -i "http://localhost:3000/api/xxx?relatedId=1"
curl.exe -i "http://localhost:3000/api/xxx?minPrice=100&maxPrice=500"

# ผสมหลายตัวกรอง + แบ่งหน้า (เช็กว่า total นับตามตัวกรอง ไม่ใช่ทั้งตาราง)
curl.exe -i "http://localhost:3000/api/xxx?name=abc&relatedId=1&page=1&limit=3"
```

## 1.4 GET list: input ผิด (คาดหวัง 400)

```bash
curl.exe -i "http://localhost:3000/api/xxx?page=0"          # page ต่ำกว่า 1
curl.exe -i "http://localhost:3000/api/xxx?page=abc"        # ไม่ใช่ตัวเลข
curl.exe -i "http://localhost:3000/api/xxx?page=-1"         # ติดลบ
curl.exe -i "http://localhost:3000/api/xxx?page=1.5"        # ทศนิยม
curl.exe -i "http://localhost:3000/api/xxx?limit=0"         # limit ต่ำกว่า 1
curl.exe -i "http://localhost:3000/api/xxx?limit=51"        # เกินเพดาน (ถ้า spec กำหนดเพดาน)
curl.exe -i "http://localhost:3000/api/xxx?unknownKey=1"    # key ที่ไม่รู้จัก (strictObject -> 400)
curl.exe -i "http://localhost:3000/api/xxx?minPrice=100"    # min ไม่มี max (ถ้า spec บังคับมาคู่กัน)
```

## 1.5 GET by id

```bash
curl.exe -i "http://localhost:3000/api/xxx/1"            # มีอยู่จริง -> 200
curl.exe -i "http://localhost:3000/api/xxx/999999"       # ไม่มีอยู่ -> 404
curl.exe -i "http://localhost:3000/api/xxx/abc"          # ไม่ใช่ตัวเลข -> 400
curl.exe -i "http://localhost:3000/api/xxx/0"            # ศูนย์ -> 400
curl.exe -i "http://localhost:3000/api/xxx/-1"           # ติดลบ -> 400
curl.exe -i "http://localhost:3000/api/xxx/1.5"          # ทศนิยม -> 400
curl.exe -i "http://localhost:3000/api/xxx/99999999999999999999"   # ใหญ่เกิน BIGINT -> 400
```

## 1.6 POST

```bash
# ปกติ -> 201 (ใช้ไฟล์ ok.json ด้านบน)
curl.exe -i -X POST "http://localhost:3000/api/xxx" -H "Content-Type: application/json" -d "@ok.json"
```

สร้างไฟล์ body ผิดแบบต่าง ๆ แล้วยิงทีละอัน (คาดหวัง 400 ทุกอัน ยกเว้นที่ระบุ):

| ไฟล์ | เนื้อหา | ทดสอบอะไร |
|---|---|---|
| `missing.json` | `{ "price": "100.50", "relatedId": 1 }` | ขาด field บังคับ (`name`) |
| `extra.json` | `{ "name": "a", "price": "100.50", "relatedId": 1, "hack": true }` | มี field เกิน (strictObject) |
| `empty-name.json` | `{ "name": "   ", "price": "100.50", "relatedId": 1 }` | ค่าว่าง/ช่องว่างล้วน |
| `bad-price.json` | `{ "name": "a", "price": "abc", "relatedId": 1 }` | ราคาไม่ใช่ตัวเลข |
| `neg-price.json` | `{ "name": "a", "price": "-5", "relatedId": 1 }` | ราคาติดลบ |
| `num-price.json` | `{ "name": "a", "price": 100.5, "relatedId": 1 }` | ราคาเป็น number (template รับแต่ string → 400) |
| `bad-fk.json` | `{ "name": "a", "price": "100", "relatedId": 999999 }` | FK ไม่มีอยู่จริง (คาดหวัง 409 ตาม template) |
| `long-name.json` | ชื่อยาวเกินกำหนด | ความยาวเกิน max |
| `dup.json` | ค่าซ้ำกับที่มีอยู่ใน field ที่ unique | ชนกับ unique (คาดหวัง 409) |

```bash
curl.exe -i -X POST "http://localhost:3000/api/xxx" -H "Content-Type: application/json" -d "@missing.json"

# Content-Type ผิด (ถ้าใช้ requireJson คาดหวัง 415)
curl.exe -i -X POST "http://localhost:3000/api/xxx" -H "Content-Type: text/plain" -d "hello"

# JSON พัง: ใช้ไฟล์ broken.json ที่มีเนื้อหา  { "name": "a",   (ไม่ปิดปีกกา)
curl.exe -i -X POST "http://localhost:3000/api/xxx" -H "Content-Type: application/json" -d "@broken.json"
```

## 1.7 PUT / PATCH / DELETE

```bash
# แก้ไข (เช็กว่า response เป็นข้อมูลหลังแก้)
curl.exe -i -X PUT "http://localhost:3000/api/xxx/1" -H "Content-Type: application/json" -d "@ok.json"

# แก้ id ที่ไม่มีอยู่ -> 404
curl.exe -i -X PUT "http://localhost:3000/api/xxx/999999" -H "Content-Type: application/json" -d "@ok.json"

# body ว่าง {} ใน PATCH (nonEmptyPatch -> 400) : ใช้ไฟล์ empty.json ที่มี {}
curl.exe -i -X PATCH "http://localhost:3000/api/xxx/1" -H "Content-Type: application/json" -d "@empty.json"

# ลบ (ตอบ 204 หรือ 200 ตาม spec) แล้วลบซ้ำอีกรอบ -> ต้องเป็น 404
curl.exe -i -X DELETE "http://localhost:3000/api/xxx/1"
curl.exe -i -X DELETE "http://localhost:3000/api/xxx/1"

# ลบแม่ที่ยังมีลูกอ้างอิง -> 409 (RELATION_CONFLICT) ถ้าไม่ได้ตั้ง Cascade
curl.exe -i -X DELETE "http://localhost:3000/api/xxx/<id ของแม่ที่มีลูก>"
```

## 1.8 route ที่ไม่มีอยู่

```bash
curl.exe -i "http://localhost:3000/api/not-exist"     # ถ้า spec ต้องการ JSON 404 ต้องเพิ่ม 404 handler
```

## 1.9 สิ่งที่ต้องดูในผลลัพธ์ทุกครั้ง

- [ ] **status code** ตรง spec ไหม (บรรทัดแรกของ `-i`)
- [ ] **รูปแบบ JSON**: `success`, `data`, `pagination`, `error.code`, `error.message` ชื่อตรงเป๊ะ
- [ ] id ในผลลัพธ์เป็น **string** (BigInt ถูกแปลงโดย json replacer) หรือ number ตรงกับที่ spec/test คาดหวังไหม
- [ ] `price` เป็น number หรือ string ตาม spec (Prisma Decimal ออกมาเป็น string)
- [ ] ข้อมูลที่ไม่ควรโผล่ (เช่น stack trace) ต้องไม่หลุดใน response
- [ ] ฝั่ง server ไม่มี error สีแดงในเทอร์มินัลที่ไม่คาดคิด

## 1.10 ทางเลือก: ไฟล์ `.http` (ถ้าติดตั้งส่วนขยาย REST Client ใน VS Code)

สร้างไฟล์ `test.http` แล้วกด "Send Request" เหนือแต่ละชุด ไม่ต้องจัดการเครื่องหมายคำพูดเลย

```http
@base = http://localhost:3000/api/xxx

### list
GET {{base}}?page=1&limit=5

### by id
GET {{base}}/1

### create
POST {{base}}
Content-Type: application/json

{
  "name": "test item",
  "price": "100.50",
  "relatedId": 1
}

### update
PUT {{base}}/1
Content-Type: application/json

{
  "name": "changed",
  "price": "120.00",
  "relatedId": 1
}

### delete
DELETE {{base}}/1
```

> ในห้องสอบ ถามก่อนว่าลงส่วนขยายใหม่ได้ไหม ถ้าไม่ได้ ใช้ `curl.exe` ได้เลยเพราะมากับ Windows 10/11

---

# ส่วนที่ 2: ใบสรุป 1 หน้า (จุดที่พลาดบ่อย)

> พิมพ์/ย่อให้อยู่ในหน้าเดียว แล้วเติม "จุดที่ฉันพลาดตอนซ้อม" ท้ายใบเอง

## ก่อนเริ่ม (ทำเสมอ)

1. `npm install`
2. เช็ก `.env` → `DB_NAME=int161_exam_db`
3. เช็กชนิด `id` ใน `schema.prisma` → **BigInt** ใช้ตรง ๆ / **Int** ต้อง `Number(id)`
4. `npx prisma generate` (อาจต้อง `--config prisma7.config.ts`) → **ไม่ generate = server ไม่ขึ้น**
5. รัน server + รัน test ดูคะแนนเริ่มต้น
6. ต่อ `errorHandler` (+ 404) ใน app **ท้ายสุดหลัง routes**

## ลืมแล้วพังบ่อยสุด

| ลืม | อาการ | แก้ |
|---|---|---|
| `await` | ได้ `{}` หรือ Promise | ใส่ `await` หน้าทุกคำสั่ง Prisma/service |
| `...paginationFields` ใน query schema | ส่ง `?page=` แล้วได้ 400 | ใส่ก่อน `.refine()` |
| `where` ใน `count()` | `total` ไม่ตรงกับ filter | ใช้ `where` เดียวกับ `findMany` |
| เช็ก `null` หลัง `findUnique` | ได้ 200 ทั้งที่ไม่เจอ | `if (!item) throw new AppError(404, ...)` |
| `body:` ใน `validate({...})` | `res.locals.input.body` เป็น undefined | ใส่ตำแหน่งที่ต้องใช้ให้ครบ |
| แมป `limit` → `size` | pagination ผิด/พัง | `{ size: limit, page, totalItems: total }` |
| `app.use(errorHandler)` | error ตอบเป็น HTML/ค้าง | วางท้ายสุด |
| เช็กด้วย `if (x)` กับค่า 0/false | เงื่อนไขหาย | ใช้ `x !== undefined` |
| ชนิด id (BigInt/Int) | Prisma error เรื่อง type | ดู H1 ใน snippets |
| `requireJson` กับ GET/DELETE | ได้ 415 | ใช้เฉพาะ POST/PUT/PATCH |
| DELETE 204 | body หลุดออกมา | `res.status(204).end()` |
| ชื่อ field ใน response | test fail ทั้งที่ logic ถูก | เทียบกับ spec ตัวต่อตัว |

## ตารางสถานการณ์ → status

| สถานการณ์ | status |
|---|---|
| input ไม่ผ่าน Zod | 400 |
| Content-Type ไม่ใช่ JSON (ถ้าใช้ requireJson) | 415 |
| ไม่พบข้อมูล / route ไม่มี | 404 |
| ค่า unique ซ้ำ (P2002) | 409 |
| FK ผิด / ลบแม่ที่มีลูก (P2003) | 409 |
| update/delete ไม่เจอ (P2025) | 404 |
| สร้างสำเร็จ | 201 |
| ลบสำเร็จ | 204 หรือ 200 ตาม spec |

## วิธีไล่หาปัญหา (ตามลำดับ)

1. อ่านข้อความ test ที่ fail: คาดหวังอะไร ได้อะไร
2. ยิงด้วย `curl.exe -i` ดู status + body จริง
3. ดู error ที่เทอร์มินัลของ server (บรรทัดแรก + path ไฟล์ของเรา)
4. ดูว่าเข้า `validate` แล้วตอบ 400 หรือเข้า `errorHandler` (รูปแบบ JSON ต่างกัน)
5. เทียบกับ spec ทีละคำ (ชื่อ field, ตัวพิมพ์เล็ก/ใหญ่, status)

## จุดที่ฉันพลาดตอนซ้อม (เติมเอง)

1. ______________________________________________
2. ______________________________________________
3. ______________________________________________
4. ______________________________________________
5. ______________________________________________

## ถามใน Channel General (ถ้า spec ไม่ชัด)

- `hasNextPage` ใน `api-response.js` ตั้งใจเป็น `page >= totalPages` หรือไม่
- แก้ไฟล์ใน `middlewares/` และ `api-response.js` ได้ไหม
- DELETE ตอบ 204 หรือ 200
- route ที่ไม่มีอยู่ ต้องตอบ 404 เป็น JSON ไหม
