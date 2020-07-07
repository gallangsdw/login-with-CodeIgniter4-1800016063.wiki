Hallo Gallang disini, dan ini adalah langkah-langkah Membuat form login dengan CodeIgniter 4. Dari beberapa Framework PHP, Codeigniter merupakan salah satu framework yang paling sering dipakai. Codeigniter adalah framework untuk menciptakan dan mengembangkan situs atau aplikasi dengan cepat yang berbasis MVC (Model-View-Controller). Ketika seorang pengguna melakukan permintaan untuk suatu resource, controller yang akan memberi respon pertama. “Controller” akan memahami permintaan pengguna dan melakukan permintaan data yang diperlukan dari “Model”. Oke langsung saja kita ke langkah yang pertama,

### Persiapan dan Instalasi

untuk instalasi sebenarnya ada 2 cara yaitu melalui composer atau mendownload secara mandiri, pada kali ini saya akan mendownload secara mandiri melalui website codeigniter di https://codeigniter.com/download seperti gambar dibawah ini

<img width="947" alt="download CI" src="https://user-images.githubusercontent.com/62320260/86773262-a3d13d80-c07f-11ea-9d95-39483febba8f.PNG">

kemudian ekstrak hasil download tadi lalu pindahkan ke folder `C:\xampp\htdocs`, jangan lupa hidupkan XAMPP terlebih dahulu. jika sudah bisa kita buka folder tadi di text editor kesayangan anda, kali ini saya menggunakan visual studio code. jika sudah, mari kita coba jalankan codeIgniter tersebut melalui cmd atau terminal yang ada di visual studio code.

<img width="716" alt="spark" src="https://user-images.githubusercontent.com/62320260/86773279-aaf84b80-c07f-11ea-8dac-01f17fcbf4b3.PNG">

jika berhasil maka http:/localhost:8080 akan menjadi seperti dibawah ini

<img width="947" alt="tes CI" src="https://user-images.githubusercontent.com/62320260/86776791-ae410680-c082-11ea-973c-072d20a34aa5.PNG">

oke, jika sudah berhasil mari kita buat database yang kita butuhkan nantinya, buka `localhost/phpmyadmin/` kemudian mari kita buat databasenya, saya membuat database dengan nama `praktikum` dengan nama tabel `users` dan struktur tabelnya seperti berikut 

<img width="705" alt="db" src="https://user-images.githubusercontent.com/62320260/86778057-1fcd8480-c084-11ea-9042-c6e80a38f56b.PNG">

> Agar tidak terjadi error, saya sarankan tidak menggunakan primary key pada kolom id karena pada saat register kita tidak menginputkan id

kemudian mari kita konfigurasi environment dengan mengubah nama file yang sebelumnya `env` menjadi `.env` kemudian ubahlah kodenya menjadi seperti dibawah ini, untuk konfigurasi database silahkan sesuaikan dengan database masing-masing

```
#--------------------------------------------------------------------
# ENVIRONMENT
#--------------------------------------------------------------------

CI_ENVIRONMENT = development

#--------------------------------------------------------------------
# APP
#--------------------------------------------------------------------

# app.baseURL = ''
# app.forceGlobalSecureRequests = false

# app.sessionDriver = 'CodeIgniter\Session\Handlers\FileHandler'
# app.sessionCookieName = 'ci_session'
# app.sessionSavePath = NULL
# app.sessionMatchIP = false
# app.sessionTimeToUpdate = 300
# app.sessionRegenerateDestroy = false

# app.cookiePrefix = ''
# app.cookieDomain = ''
# app.cookiePath = '/'
# app.cookieSecure = false
# app.cookieHTTPOnly = false

# app.CSRFProtection  = false
# app.CSRFTokenName   = 'csrf_test_name'
# app.CSRFCookieName  = 'csrf_cookie_name'
# app.CSRFExpire      = 7200
# app.CSRFRegenerate  = true
# app.CSRFExcludeURIs = []

# app.CSPEnabled = false

#--------------------------------------------------------------------
# DATABASE
#--------------------------------------------------------------------

 database.default.hostname = localhost
 database.default.database = praktikum
 database.default.username = root
 database.default.password = 
 database.default.DBDriver = MySQLi
```
hapus tanda # untuk mengaktifkan perintah

<img width="599" alt="env1" src="https://user-images.githubusercontent.com/62320260/86780782-522cb100-c087-11ea-8c76-604f7fd60dcd.PNG">

<img width="573" alt="env2" src="https://user-images.githubusercontent.com/62320260/86780787-535dde00-c087-11ea-8731-91281299373d.PNG">

### Konfigurasi Controller

Langkah selanjutnya adalah melakukan konfigurasi pada controller dimana sebelumnya file `home.php` yang memegang control, kini akan kita rubah dimana file `users.php` yang menjadi controller. silahkan gandakan file `home.php` dan ubah namanya menjadi `users.php` dan rubah kodenya menjadi seperti berikut ini
```
?php namespace App\Controllers;

use App\Models\UserModel;

class Users extends BaseController
{
    public function index()
    {
      echo "<h1>Users</h1>";
    }
}
```

<img width="439" alt="users awal" src="https://user-images.githubusercontent.com/62320260/86781582-4988aa80-c088-11ea-97bf-710d35ecfc74.PNG">

dengan kode tersebut maka halaman awal akan berubah menjadi `Users` dengan cara melakukan konfigurasi router setup dan router definitions pada `router.php` seperti berikut ini
```
* --------------------------------------------------------------------
 * Router Setup
 * --------------------------------------------------------------------
 */
$routes->setDefaultNamespace('App\Controllers');
$routes->setDefaultController('Users');
$routes->setDefaultMethod('index');
$routes->setTranslateURIDashes(false);
$routes->set404Override();
$routes->setAutoRoute(true);

/**
 * --------------------------------------------------------------------
 * Route Definitions
 * --------------------------------------------------------------------
 */

// We get a performance increase by specifying the default
// route since we don't have to scan directories.
$routes->get('/', 'Users::index');
```
<img width="583" alt="rout awal" src="https://user-images.githubusercontent.com/62320260/86782525-5bb71880-c089-11ea-80ad-a7331628caa7.PNG">

jika kita cek maka halaman awal `http://localhost:8080/` akan berubah seperti berikut ini, selamat anda berhasil melakukan routing dari `home.php` ke `users.php`

<img width="716" alt="tes router" src="https://user-images.githubusercontent.com/62320260/86783169-27902780-c08a-11ea-871b-0814cf896df5.PNG">

### Membuat desain UI website dengan bootstrap

Masuk ke folder `views` dan buat folder baru `templates` lalu buat file `header.php` dan `footer.php`. file `header.php` akan menjadi header UI pada tampilan login dan dashboard dan file `footer.php` juga seperti itu. Jika sudah membuat kedua file tersebut didalah folder `templates` maka langsung meluncur ke https://getbootstrap.com/ untuk membuat desain header dan navbar, kemudian kodenya seperti dibawah ini untuk header dan navbar
```
<!DOCTYPE html>
<html lang="en" dir="ltr">
  <head>
    <meta charset="utf-8">
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css" integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm" crossorigin="anonymous">
    <link rel="stylesheet" href="/assets/css/style.css">
    <title></title>
  </head> 
  <body>
    <?php
      $uri = service('uri');
     ?>
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
      <div class="container">
      <a class="navbar-brand" href="/">Sadewa Kost</a>
      <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarSupportedContent">
        <ul class="navbar-nav mr-auto">
          <li class="nav-item <?= ($uri->getSegment(1) == '' ? 'active' : null) ?>">
            <a class="nav-link" href="/">Login</a>
          </li>
          <li class="nav-item <?= ($uri->getSegment(1) == 'register' ? 'active' : null) ?>">
            <a class="nav-link" href="/register">Register</a>
          </li>
        </ul>
        <?php endif; ?>
      </div>
      </div>
    </nav>
```

<img width="654" alt="header" src="https://user-images.githubusercontent.com/62320260/86785518-f402cc80-c08c-11ea-91be-fbd8c38604e6.PNG">

desain navbar sudah ada, kemudian kita buat file css dengan membuat folder `assets` didalam folder `public`. lalu kita buat file `style.css` dengan kode dibawah ini
```
body{
    background-color: #e1e1e1;
  }
```

<img width="486" alt="css awal" src="https://user-images.githubusercontent.com/62320260/86786834-a5eec880-c08e-11ea-9176-f0659b83a4bb.PNG">

Oke jika sudah mari kita kembali ke folder `views` dan buat file dengan nama `login.php`. Untuk desainnya sendiri menggunakan bootstrap sehingga kodenya akan seperti ini
```
<div class="container">
  <div class="row">
    <div class="col-12 col-sm-8 offset-sm-2 col-md-6 offset-md-3 mt-5 pt-3 pb-3 bg-white from-wrapper">
      <div class="container">
        <h3>Login</h3>
        <hr>
        <form class="" action="/" method="post">
          <div class="form-group">
           <label for="email">Email address</label>
           <input type="text" class="form-control" name="email" id="email" value="<?= set_value('email') ?>">
          </div>
          <div class="form-group">
           <label for="password">Password</label>
           <input type="password" class="form-control" name="password" id="password" value="">
          </div>
          <div class="row">
            <div class="col-12 col-sm-4">
              <button type="submit" class="btn btn-primary">Login</button>
            </div>
            <div class="col-12 col-sm-8 text-right">
              <a href="/register">Don't have an account yet?</a>
            </div>
          </div>
        </form>
      </div>
    </div>
  </div>
</div>
```

<img width="651" alt="login awal" src="https://user-images.githubusercontent.com/62320260/86788491-717c0c00-c090-11ea-976b-4168bffab92d.PNG">

> pada gambar screenshot tersebut terdapat script php, hal tersebut berguna untuk alert jika login berhasil, hal ini akan dijelaskan selanjutnya. anda dapat mengabaikannya

setelah membuat halaman login, selanjutnya adalah membuat desain halaman register dengan membuat file `register.php` didalam folder `views`. Kodenya seperti berikut
```
<div class="container">
  <div class="row">
    <div class="col-12 col-sm-8 offset-sm-2 col-md-6 offset-md-3 mt-5 pt-3 pb-3 bg-white from-wrapper">
      <div class="container">
        <h3>Register</h3>
        <hr>
        <form class="" action="/register" method="post">
          <div class="row">
            <div class="col-12 col-sm-6">
              <div class="form-group">
               <label for="firstname">First Name</label>
               <input type="text" class="form-control" name="firstname" id="firstname" value="<?= set_value('firstname') ?>">
              </div>
            </div>
            <div class="col-12 col-sm-6">
              <div class="form-group">
               <label for="lastname">Last Name</label>
               <input type="text" class="form-control" name="lastname" id="lastname" value="<?= set_value('lastname') ?>">
              </div>
            </div>
            <div class="col-12">
              <div class="form-group">
               <label for="email">Email address</label>
               <input type="text" class="form-control" name="email" id="email" value="<?= set_value('email') ?>">
              </div>
            </div>
            <div class="col-12 col-sm-6">
              <div class="form-group">
               <label for="password">Password</label>
               <input type="password" class="form-control" name="password" id="password" value="">
             </div>
           </div>
           <div class="col-12 col-sm-6">
             <div class="form-group">
              <label for="password_confirm">Confirm Password</label>
              <input type="password" class="form-control" name="password_confirm" id="password_confirm" value="">
            </div>
          </div>
          </div>

          <div class="row">
            <div class="col-12 col-sm-4">
              <button type="submit" class="btn btn-primary">Register</button>
            </div>
            <div class="col-12 col-sm-8 text-right">
              <a href="/">Already have an account</a>
            </div>
          </div>
        </form>
      </div>
    </div>
  </div>
</div>
```
<img width="651" alt="form register" src="https://user-images.githubusercontent.com/62320260/86789741-d5530480-c091-11ea-8cc1-2086053fc8cc.PNG">

Langkah terakhir adalah membuat footer pada `footer.php` dalam folder `templates` dengan kode sebagai berikut, kode tersebut berguna untuk melihat aktivitas pada web tersebut
```
<script src="https://code.jquery.com/jquery-3.2.1.slim.min.js" integrity="sha384-KJ3o2DKtIkvYIK3UENzmM7KCkRr/rE9/Qpg6aAZGJwFDMVNA/GpGFF93hXpG5KkN" crossorigin="anonymous"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.12.9/umd/popper.min.js" integrity="sha384-ApNbgh9B+Y1QKtv3Rn7W3mgPxhU9K/ScQsAP7hUibX39j7fakFPskvXusvfa0b4Q" crossorigin="anonymous"></script>
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/js/bootstrap.min.js" integrity="sha384-JZR6Spejh4U02d8jOt6vLEHfe/JQGiRRSQQxSfFWpi1MquVdAyjUar5+76PVCmYl" crossorigin="anonymous"></script>
</body>
</html>
```
<img width="658" alt="footer" src="https://user-images.githubusercontent.com/62320260/86791151-6ecee600-c093-11ea-9bf3-0619f5f944eb.PNG">

jika desain sudah dibuat maka diinisiasikan ke controller pada `Users.php` dengan kode sebagai berikut, method index untuk halaman login dan method register untuk halaman register
```
<?php namespace App\Controllers;

use App\Models\UserModel;

class Users extends BaseController
{
	public function index()
	{
		$data = [];
		helper(['form']);
                echo view('templates/header', $data);
		echo view('login');
		echo view('templates/footer');
	}

        public function register(){
		$data = [];
		helper(['form']);
                echo view('templates/header', $data);
		echo view('register');
		echo view('templates/footer');
	}
}

```
<img width="600" alt="users register awal" src="https://user-images.githubusercontent.com/62320260/86800929-b8243300-c09d-11ea-856f-b1ef17ec7af2.PNG">

apakah sudah selesai? hohoho tentu saja belum, langkah selanjutnya adalah konfigurasi `routes.php` agar halaman register dapat terpanggil. sesuaikan kode pada `routes.php`seperti dibawah ini
```
 * --------------------------------------------------------------------
 * Router Setup
 * --------------------------------------------------------------------
 */
$routes->setDefaultNamespace('App\Controllers');
$routes->setDefaultController('Users');
$routes->setDefaultMethod('index');
$routes->setTranslateURIDashes(false);
$routes->set404Override();
$routes->setAutoRoute(true);

/**
 * --------------------------------------------------------------------
 * Route Definitions
 * --------------------------------------------------------------------
 */

// We get a performance increase by specifying the default
// route since we don't have to scan directories.
$routes->get('/', 'Users::index');
$routes->match(['get','post'],'register', 'Users::register');
```
<img width="600" alt="users register awal" src="https://user-images.githubusercontent.com/62320260/86800929-b8243300-c09d-11ea-856f-b1ef17ec7af2.PNG">

jika sudah sesuai maka kita coba buka http://localhost:8080/ maka hasilnya akan seperti ini

<img width="923" alt="ui login" src="https://user-images.githubusercontent.com/62320260/86802296-17367780-c09f-11ea-8114-50750e623cfd.PNG">

<img width="916" alt="ui regis" src="https://user-images.githubusercontent.com/62320260/86802301-1867a480-c09f-11ea-978a-23e8f4ef1483.PNG">

### Registrasi Pengguna

Pada bagian kali ini kita akan membuat registrasi pengguna, oke langsung saja