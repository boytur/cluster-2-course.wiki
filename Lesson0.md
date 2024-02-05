
<details>
<summary>Introduction to MVC architecture and Laravel concepts and ORM</summary>

# MVC คืออะไร ?
> แนวคิดของ MVC นั้นจะใช้หลักการของ OOP ซึ่งแบ่งการทำงานหลักๆให้เป็นรูปแบบของ object โดยที่ MVC นั้นกำหนดชื่อ object มาให้เรียบร้อยแล้วตามชื่อเลยก็คือ model view controller ซึ่งมีกติกาคือ การทำงานของทั้ง 3 object นี้จะแยกการทำงานอย่างชัดเจนห้ามก้าวก่ายงานกันเด็ดขาด
 
  <img align="center" src="https://b2dmain-ruk.cdn.jelastic.net/wp-content/uploads/2020/03/Untitled-Diagram.png.webp"/>
   <br/>
   
  ### View = หน้า UI ที่เรามองเห็น
  
  <img src = "https://budibase.com/blog/crud-app/images/read.webp"/>
  <br/>
   
  ### Model = ส่วนของโครงสร้างข้อมูล
  
   <img src ="https://miro.medium.com/v2/resize:fit:1090/1*wSuxDvofg9MRYPW2_l5v_A.png"/>
   
  ### Controller = ส่วนของ logic ที่ต้องทำการประมวลผล 
  - ตัวอย่าง controller ใน Laravel10
  
  ```
  <?php

namespace App\Http\Controllers;

use App\Models\M_titles;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Redirect;

class C_title extends Controller
{
    public function index(){

        $data['titles'] = M_titles::all();
        return view('titles.index', $data);
    }

    public function create(){

    }

    public function store(Request $request){
        $tit_name = $request->input('tit_name');
        $tit_is_active = $request->input('tit_is_active');

        if($tit_is_active == "on"){
            $tit_is_active = 1;
        }
        else{
            $tit_is_active = 0;
        }

        $m_title = new M_titles;
        $m_title -> tit_name = $tit_name;
        $m_title -> tit_is_active = $tit_is_active;
        $m_title -> save();

        return Redirect::to('/title');

    }
}
  ```
  
  ### ทบทวน 
  ``View คือ ?``
  ``Model คือ ?``
  ``Controller ?``
  
</details>

<details>
<summary>Boostrap5 & pure CSS concept</summary>

# Boostrap คือ ?
> มันก็ CSS Framework ทั่วไปนั่นแหละ Framework ?
### แล้วทำไมไม่ใช้ CSS ล่ะ ?
### ต้องรู้ CSS เพียวมาก่อนไหม ?
### คอร์สนี้จะนานไหม ?
</details>

<details>
<summary>Git & github</summary>

> Git เป็นเครื่องมือที่ช่วยจัดการเวอร์ชันของโค้ดให้กับเรา โดยจะ**เก็บประวัติว่าไฟล์แต่ละไฟล์ถูกสร้าง/ลบ/แก้ไขโดยใคร เมื่อไหร่ และอย่างไรเอาไว้ทั้งหมด** ทำให้เราสามารถติดตามการเปลี่ยนแปลงของโค้ดได้ตลอด หรือแม้กระทั่งย้อนเวลาโค้ดกลับไปก่อนตอนที่จะพังก็ยังทำได้

``Git branch ? ``
``Git clone ? ``
``Git commit ?``
``Git push ?``
``Git merge ?``

- พิเศษใส่ไข่ มาเรียนเรื่อง   ``commit ยังไงให้ best practices`` เพื่อนในทีมไม่งง เราเองก็อ่านง่าย [=> best practices สำหรับ git commit](https://blog.2my.xyz/2021/10/30/git-conventional-commits/)
</details>

<details>
<summary>Project overview (งานที่ต้องทำทั้งหมด)</summary>
</details>


<details>
<summary>Creat project using Laravel10</summary>

```
composer create-project laravel/laravel basic-crud-lms
```

</details>