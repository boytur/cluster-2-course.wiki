# 1. Database and ERD design
<img src="https://f005.backblazeb2.com/file/posyayee-v2/toto-list-erd.png" alt="erd"/>

# 2. Install and setup project

```
composer create-project laravel/laravel basic-crud
```

#### install project using laravel10

```
composer create-project laravel/laravel basic-crud
```
#### setup database and env

```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=crud
DB_USERNAME=root
DB_PASSWORD=
```
# 3. Edit User model and migration 

- Model/User.php

```
<?php

namespace App\Models;

// use Illuminate\Contracts\Auth\MustVerifyEmail;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable;

    /**
     * The attributes that are mass assignable.
     *
     * @var array<int, string>
     */
    protected $fillable = [
        'user_name',
        'user_email',
        'user_password',
        'user_image'
    ];

    /**
     * The attributes that should be hidden for serialization.
     *
     * @var array<int, string>
     */
    protected $hidden = [
        'user_password',
    ];

    /**
     * The attributes that should be cast.
     *
     * @var array<string, string>
     */
    protected $casts = [
        'user_password' => 'hashed',
    ];
}

```
- 2014_10_12_000000_create_users_table.php
```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('users', function (Blueprint $table) {
            $table->id();
            $table->string('user_name');
            $table->string('user_email')->unique();
            $table->string('user_password');
            $table->string('user_image')->nullable();
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('users');
    }
};

```
- Create todo list model with migration 
```
php artisan make:model -m Todo
```
- 2024_02_12_121129_create_todos_table.php

```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('todos', function (Blueprint $table) {
            $table->id();
            $table->string('title')->nullable(false);
            $table->string('notes')->nullable();
            $table->boolean('status')->defaultValue(false); // done , not done

            // foreign keys
            $table->unsignedBigInteger('user_id');
            $table->foreign('user_id')->references('id')->on('users')->onDelete('cascade');
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('todos');
    }
};

```
- Migate model User
```
php artisan migrate --path=database/migrations/2014_10_12_000000_create_users_table.php
```
- Migrate model Todo
```
php artisan migrate --path=database/migrations/2024_02_12_121129_create_todos_table.php
```
- Result

<img src="https://f005.backblazeb2.com/file/posyayee-v2/db.png"/>

# 4. Login/Reggister page (UI)
- สร้าง auth folder มาใน view พร้อม login, register

![auth](https://f005.backblazeb2.com/file/posyayee-v2/auth.png)

- สร้าง controller ของ auth controller 

```
php artisan make:controller authController
```
```
composer require realrashid/sweet-alert
```