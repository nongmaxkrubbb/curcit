# การทำงานร่วมกันด้วย Git และ Branching — ระบบจัดการพนักงาน (employee-system)

โจทย์นี้ให้ฝึกใช้ Git แบบแยก Branch ต่อฟีเจอร์ (Feature Branch Workflow) แล้ว merge กลับเข้า `main` โดยแต่ละฟีเจอร์คือฟังก์ชัน Python หนึ่งตัว ด้านล่างคือขั้นตอนทั้งหมดตั้งแต่สร้าง repo จนถึงตรวจผลลัพธ์

---

## 1. สร้าง Repository

```bash
mkdir employee-system
cd employee-system
git init
echo "# employee-system" > README.md
git add README.md
git commit -m "initial commit: setup repo and readme"
```

จุดนี้จะได้ commit แรกบน branch `main` (ตรงกับ `1958cc2 initial commit: setup repo and readme` ใน log ตัวอย่าง)

---

## 2. สร้างและทำงานใน Branch แต่ละฟีเจอร์

โจทย์กำหนดให้มี 3 ฟีเจอร์ แยกคนละไฟล์ คนละ branch:

| Branch | ไฟล์ | หน้าที่ |
|---|---|---|
| `feature/add_employee` | `add_employee.py` | เพิ่มพนักงาน |
| `feature/remove_employee` | `remove_employee.py` | ลบพนักงาน |
| `feature/search_employee` | `search_employee.py` | ค้นหาพนักงาน |

### 2.1 feature/add_employee

```bash
git checkout -b feature/add_employee
```

สร้างไฟล์ `add_employee.py`:

```python
# add_employee.py
def add_employee(employees, name):
    employees.append(name)
    return employees
```

commit ด้วยข้อความตาม convention (`feat: ...`):

```bash
git add add_employee.py
git commit -m "feat: add add_employee functionality"
```

กลับไป merge เข้า `main`:

```bash
git checkout main
git merge feature/add_employee
```

### 2.2 feature/remove_employee

```bash
git checkout -b feature/remove_employee
```

สร้างไฟล์ `remove_employee.py`:

```python
# remove_employee.py
def remove_employee(employees, name):
    if name in employees:
        employees.remove(name)
    return employees
```

commit และ merge:

```bash
git add remove_employee.py
git commit -m "feat: add remove_employee functionality"
git checkout main
git merge feature/remove_employee
```

### 2.3 feature/search_employee

```bash
git checkout -b feature/search_employee
```

สร้างไฟล์ `search_employee.py`:

```python
# search_employee.py
def search_employee(employees, name):
    return name in employees
```

commit และ merge:

```bash
git add search_employee.py
git commit -m "feat: add search_employee functionality"
git checkout main
git merge feature/search_employee
```

> **หลักการ commit message**: ใช้ convention รูปแบบ `feat: <อธิบายสั้น ๆ ว่าเพิ่มอะไร>` เพื่อให้ดูจาก log แล้วเข้าใจได้ทันทีว่าแต่ละ commit ทำอะไร โดยไม่ต้องเปิดโค้ดดู

---

## 3. สร้าง main.py รวมทุกฟังก์ชัน

หลัง merge ครบทั้ง 3 branch เข้ามาที่ `main` แล้ว ให้สร้างไฟล์ `main.py` ที่ import ฟังก์ชันจากแต่ละไฟล์มาทดสอบใช้งานจริง:

```python
# main.py
from add_employee import add_employee
from remove_employee import remove_employee
from search_employee import search_employee

employees = []
employees = add_employee(employees, "Alice")
employees = add_employee(employees, "Bob")
employees = remove_employee(employees, "Alice")

print(search_employee(employees, "Bob"))    # Output: True
print(search_employee(employees, "Alice"))  # Output: False
```

commit ไฟล์นี้บน `main` เลย (ไม่ต้องแยก branch เพราะเป็นไฟล์รวมผลลัพธ์):

```bash
git add main.py
git commit -m "feat: add main functionality"
```

---

## 4. รันและตรวจผลลัพธ์

```bash
python main.py
```

ผลลัพธ์ที่ควรได้:

```
True
False
```

**อธิบายว่าทำไมได้ผลนี้:**
- `add_employee` เพิ่ม "Alice" แล้ว "Bob" เข้า list → `["Alice", "Bob"]`
- `remove_employee` ลบ "Alice" ออก → เหลือ `["Bob"]`
- `search_employee(employees, "Bob")` → `"Bob"` อยู่ใน list → `True`
- `search_employee(employees, "Alice")` → `"Alice"` ถูกลบไปแล้ว ไม่อยู่ใน list → `False`

---

## 5. ตรวจสอบประวัติด้วย git log --graph

```bash
git log --graph --oneline --all
```

ผลลัพธ์ที่ควรได้ (รูปแบบเดียวกับตัวอย่างในโจทย์):

```
* 0f942c8 (HEAD -> main) feat: add main functionality
*   2587fe Merge branch 'feature/search_employee'
|\
| * 251f8de (feature/search_employee) feat: add search_employee functionality
|/
*   6654b7f Merge branch 'feature/remove_employee'
|\
| * 1c985a1 (feature/remove_employee) feat: add remove_employee functionality
|/
*   f1c76c7 Merge branch 'feature/add_employee'
|\
| * e26fd8b (feature/add_employee) feat: add add_employee functionality
|/
* 1958cc2 initial commit: setup repo and readme
```

**อ่านกราฟนี้ยังไง:**
- แต่ละ `*` คือ 1 commit
- เส้นที่แตกออกไปด้านข้าง (`|\` ... `|/`) คือช่วงที่ branch แยกออกจาก `main` แล้ว merge กลับเข้ามา
- ลำดับจากล่างขึ้นบน = ลำดับเวลา: initial commit → merge add_employee → merge remove_employee → merge search_employee → เพิ่ม main.py

---

## 6. สรุปคำสั่งทั้งหมด (เรียงตามลำดับ)

```bash
# 1) สร้าง repo
mkdir employee-system && cd employee-system
git init
echo "# employee-system" > README.md
git add README.md
git commit -m "initial commit: setup repo and readme"

# 2) feature/add_employee
git checkout -b feature/add_employee
# สร้าง add_employee.py แล้ว
git add add_employee.py
git commit -m "feat: add add_employee functionality"
git checkout main
git merge feature/add_employee

# 3) feature/remove_employee
git checkout -b feature/remove_employee
# สร้าง remove_employee.py แล้ว
git add remove_employee.py
git commit -m "feat: add remove_employee functionality"
git checkout main
git merge feature/remove_employee

# 4) feature/search_employee
git checkout -b feature/search_employee
# สร้าง search_employee.py แล้ว
git add search_employee.py
git commit -m "feat: add search_employee functionality"
git checkout main
git merge feature/search_employee

# 5) main.py
# สร้าง main.py แล้ว
git add main.py
git commit -m "feat: add main functionality"

# 6) ตรวจผลลัพธ์
python main.py
git log --graph --oneline --all
```

---

## สิ่งที่ต้องส่ง (ตามโจทย์)

1. คำสั่งทั้งหมดที่ใช้ (ตามลำดับด้านบน)
2. ผลลัพธ์การรัน `python main.py` → `True` / `False`
3. ผลลัพธ์ `git log --graph --oneline --all` ที่แสดงกราฟ merge ครบทั้ง 3 feature branch เข้า `main`
