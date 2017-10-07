Form Model adalah library khusus framework laravel untuk mempermudah pembuatan form create dan edit data berdasarkan model tertentu.

## Kebutuhan

* PHP >= 7.0
* Laravel 5.5

## Instalasi

#### Install Form Model

Buka terminal/cmd, masuk ke direktori proyek laravel kamu. Kemudian ketikkan perintah composer berikut:

```
composer require laraspells/form-model:dev-master
```

#### Publish Konfigurasi (opsional)

Jika kamu ingin melakukan perubahan pada konfigurasi view form, view fields, dsb. 
Kamu dapat melakukan publish konfigurasi terlebih dahulu menggunakan perintah dibawah ini:

```
php artisan vendor:publish --provider=LaraSpells\\FormModel\\ServiceProvider --tag=config
```

## Memulai

Untuk sementara, silahkan simak [**video ini**](https://www.facebook.com/em.sifa/videos/2182987008382294/) untuk melihat alur kerja form model.

## Konsep

Pada dasarnya form model hanyalah sebuah objek yang menampung spesifikasi formulir pada (eloquent) model tertentu yang ingin dilakukan proses create atau update. Spesifikasi-spesifikasi ini didefinisikan melalui array dan method-method yang telah disediakan.

Selanjutnya form model memanfaatkan spesifikasi tersebut untuk melakukan rendering dan submitting (proses create/update model).

Untuk melakukan rendering, form model memaksimalkan kemampuan Blade pada laravel, seperti fitur `@include`, `@component`, dsb untuk management view. Untuk contoh bagaimana form model mengelola file viewnya, kamu dapat melihat pada folder form [bs3 ini](https://github.com/laraspells/form-model/tree/master/src/resources/views/bs3).

Untuk lebih mudahnya, perhatikan setup form model dibawah ini:

```php
// file: app/Http/Controllers/ProductController.php
...

protected function form(Product $product)
{
    return FormModel::make($product, [
        'name' => [
            'input' => 'text',
            'label' => 'Name',
            'maxlength' => 120,
            'rules' => 'required|max:120'
        ],
        'slug' => [
            'input' => 'text',
            'label' => 'Slug',
            'maxlength' => 120,
            'rules' => 'required|max:120|unique:products,slug'
        ],
        'description' => [
            'input' => 'textarea',
            'label' => 'Description',
            'rules' => 'required'
        ],
        'image' => [
            'input' => "image",
            'label' => "Image",
            'delete_old_file' => true,
            'upload_disk' => 'uploads',
            'upload_path' => 'product/images',
            'rules' => 'required|image|max:2048'
        ]
    ]);
}

...
```

Form model tersebut, jika di `render()` menggunakan form template bs3, akan menghasilkan struktur view seperti dibawah ini:

![Concept: View Structure](https://raw.githubusercontent.com/wiki/laraspells/form-model/img/concept.png)

Dan tentu saja, kamu dapat mengirimkan view data tambahan ke setiap bagian view tersebut, ataupun jika kamu ingin menggunakan field khusus yang menggunakan plugin seperti ckeditor, tinymce, input mask, dsb, kamu dapat menambahkan view field type kamu sendiri dan mendaftarkannya pada file konfigurasi, ataupun melalui method `withInputViews`.

Hal yang perlu kamu ketahui selanjutnya, form model memanfaatkan property `exists` (boolean) pada Eloquent. Property exists ini mengindikasikan sebuah model terdapat pada database atau tidak. Form model memanfaatkan property ini untuk menentukan proses yang dilakukan adalah proses create atau proses edit.

Contoh: 

```php
$this->form(new Product)->render(); // will render form create product
$this->form(Product::findOrFail(1))->render(); // will render form edit product

$this->form(new Product)->submit($request); // will insert new product
$this->form(Product::findOrFail(1))->submit($request); // will update product
```

