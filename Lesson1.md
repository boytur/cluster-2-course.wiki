<details>
<summary>เพิ่มเติมเกี่ยวกับ ORM </summary>

> **Object Relational Mapping** (ORM)  ?

# ตัวอย่างคำสั่ง ORM ของ Laravel
```
php  artisan  make:model  User //สร้าง model
```
```
$users  =  User::all(); //ดึงข้อมูลทั้งหมด
```
```
//หา user ด้วย primary key 
$user  =  User::find(1);

//ลองดั้ม username ออกมาดู
var_dump($user->name);
```
```

```
```
composer create-project laravel/laravel basic-crud
```

</details>

<details>
<summary>Creat project using Laravel10</summary>

```
composer create-project laravel/laravel basic-crud
```

</details>