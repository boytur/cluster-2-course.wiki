# ORM ? 
> **Object Relational Mapping** (ORM)  ?

### สร้างโมเดล

```
php  artisan  make:model  User //สร้าง model
```
### ดึงข้อมูลทั้งหมด

```
$users  =  User::all(); //ดึงข้อมูลทั้งหมด
```

### ดึงข้อมูลด้วย primarykey
```
//หา user ด้วย primary key 
$user  =  User::find(1);

//ลองดั้ม username ออกมาดู
var_dump($user->name);
```


