# Overview #
phpFramewerk adalah framework open source yang diarahkan untuk pengembangan aplikasi yang menggunakan Web Service berbasis REST. Pertama kali dikembangkan oleh Wibisono Sastrodiwiryo pada 10 Apr 2001 dengan nama [phpMember](http://www.cybergl.co.id/dev.php?product=phpMember) sebagai framework untuk pengembangan aplikasi CMS dalam PHP. Rilis untuk publik dengan lisensi GPL hingga versi 0.1.0 di [Freshmeat](http://freecode.com/projects/phpmember) karena penggunaannya lebih banyak untuk proyek internal.

## Naming Convention

### Global Variables and Functions

* diawali dengan underscore dan diikuti dengan nama variabel huruf besar semua
* jika lebih dari satu kata maka pisahkan dengan underscore  

### Classes

* diawali dengan huruf besar 
* jika lebih dari satu kata maka pisahkan dengan underscore 

### Class Variables and Methods

* untuk variabel public diawali dengan nama dengan huruf kecil 
* untuk variabel lokal (private) diawali dengan underscore  
* nama method/function diawali dengan nama huruf kecil untuk kata pertama
* jika nama lebih dari satu kata maka kata selanjutnya disambung tapi huruf pertamanya huruf besar
* nama method/function diberi spasi, kemudian untuk memanggilnya tanpa spasi

### Constants

* selalu huruf besar semua
* jika lebih dari satu kata maka dipisah dengan underscore

> Referensi: [http://pear.php.net/manual/en/standards.naming.php](http://pear.php.net/manual/en/standards.naming.php)

## Directory Structure

> - project
>   - apps
>     - app1
>       - model
>       - view
>       - xml
>       - json
>     - app2
>       - model
>       - view
>       - xml
>       - json
>   - core
>     - init
>     - config
>     - lib
>     - template
>       - general
>       - cache
>       - template_app1
>       - template_app2
>   - public (web root htdocs)
>     - img
>     - js
>     - css
>   - vendor
>     - composer
>     - nikic
>     - twig

## Manifest

Framework ini berisi 6 subfolder, salah satu subfoldernya diset sebagai rootweb. Untuk meningkatkan keamanan jangan tempatkan semua subfolder pada rootweb, hanya subfolder ./public/ yang menjadi rootweb. Folder-folder tersebut adalah:
<pre>
 ./app/ berisi file-file data dalam format xml
 ./config/ berisi file-file konfigurasi
 ./public/ berisi file-file yang dapat diakses dari browser (rootweb) 
 ./lib/ berisi file library
 ./template/ berisi file-file template
 ./vendor/ berisi modul-modul luar yang menjadi dependency
 ./composer.json
</pre>
h3. Folder ./app/

Semua aplikasi nanti akan ditempatkan di bawah folder app ini. Satu subfolder satu aplikasi. Contohnya satu aplikasi yang diberi nama Home, maka foldernya adalah /home sbb:

<pre>
./app/home/model/
./app/home/view/
./app/home/index.php
</pre>

Pada subfolder model diletakkan semua script model, terdapat satu script yang wajib ada yaitu:

`./app/home/model/index.php`

yang isinya sbb:

<pre>
namespace Home\model;
 class index {
  function __construct () {
   $this->templateDir=__DIR__."/../view";
   $this->controller=__DIR__."/../index.php";
   $this->baseName="home";
  }	
 }
</pre>
Kemudian file:

`./app/home/index.php`

Isinya adalah script controller untuk aplikasi tersebut:
<pre>
 $doc->content("index.html");

 $doc->body("contents",$doc->content);
 $doc->body("pageTitle",'Government 2.0 StarterKit');
 $doc->body("title",'Bappenas');

 echo $template->render($doc->body);
</pre>

Pada baris pertama diisi dengan file 

## Folder ./config/

Terdapat satu file penting


` ./config/init.php file untuk inisialisasi framework.`


## Folder ./public/

Jadikan folder ini sebagai rootweb dan buat sebuah file .htaccess sbb:

<pre>
 RewriteEngine on

 RewriteCond %{REQUEST_FILENAME} !-f
 RewriteCond %{REQUEST_FILENAME} !-d
 RewriteRule ^(.+)$ index.php/ [NC,L]
</pre>

Selain itu tempatkan semua sub-folder yang akan diakses melalui browser seperti /images /css /js dst...

Satu-satunya file index.php yang ditempatkan di folder ini adalah script yang berfungsi sebagai router:

<pre>
 require_once __DIR__."/../config/init.php";

 try {
 	if (file_exists($found->controller)) {
 		include ($found->controller);
 	} else {throw new Exception("No Controller Found");}
 } catch (Exception $e) {
 	echo $e->getMessage();
 }
</pre>

## Folder ./template/base/ (template utama)

<pre>
 ./template/base/baseLayout.php
 ./template/base/baseBody.php
 ./template/base/baseHeader.php
 ./template/base/baseFooter.php
 ./template/base/baseSideNav.php
</pre>

## Folder ./template/cache/

Untuk kepentingan meningkatkan performance, tidak ada yang harus dikerjakan di sini

# Basic Concept

## ./public/index.php

File index menerima request kemudian me-require script init untuk membaca daftar route. 
<pre>
 require_once __DIR__."/../config/init.php";

 try {
 	if (file_exists($found->controller)) {
 		include ($found->controller);
 	} else {throw new Exception("No Controller Found");}
 } catch (Exception $e) {
 	echo $e->getMessage();
 }
</pre>
## ./lib/init.php

Pada script init terdapat daftar router web sehingga framework tau kemana mesti mengarahkan sebuah request. Misalnya jika yang dipanggil adalah www.domain.go.id/admin maka router web akan mengarahkan ke controller di folder /app/admin/index.php

Jika yang dipanggil adalah www.domain.go.id/user maka router web akan mengarahkan ke controller di folder `/app/user/index.php`

Jika yang dipanggil adalah root web www.domain.go.id/ maka akan diarahkan ke controller di folder /app/home/index.php

## ./app/[routed-controller]/index.php

[routed-controller] adalah nama aplikasi MVC ditempatkan. Misalnya untuk default ada folder /app/home. Isinya adalah untuk mempersiapkan content yang akan dimuat, contoh sbb:
<pre>
 $doc->content("index.html");
 $doc->body("contents",$doc->content);
 $doc->body("pageTitle",'Government 2.0 StarterKit');
 $doc->body("title",'Bappenas');
 echo $template->render($doc->body);
</pre>
Fungsi render di atas akan memanggil template baseLayout.html untuk layout tampilan.

## ./template/base/baseLayout.html

Ubahlah file html di bawah ini untuk mengubah layout tampilan web
<pre>

  &lt;!DOCTYPE html&gt;

  &lt;html lang="en"&gt;
  &lt;head&gt;
  	{% block head %} {% endblock %}
  &lt;/head&gt;
  &lt;body class="theme-turquoise fixed-footer fixed-header"&gt;
  	&lt;div id="theme-wrapper"&gt;

  		&lt;header class="navbar" id="header-navbar"&gt;
  			&lt;div class="container"&gt;
  				{% block header %} {% endblock %}
  			&lt;/div&gt;
  		&lt;/header&gt;

  		&lt;div id="page-wrapper" class="container"&gt;
  			&lt;div class="row"&gt;
  				&lt;div id="nav-col"&gt;
  				  &lt;section id="col-left" class="col-left-nano"&gt;
  				    &lt;div id="col-left-inner" class="col-left-nano-content"&gt;
  					&lt;div class="collapse navbar-collapse navbar-ex1-collapse" id="sidebar-nav"&gt;
  						{% block sideNav %} {% endblock %}
  					&lt;/div&gt;
  				    &lt;/div&gt;
  				  &lt;/section&gt;
  				  &lt;div id="nav-col-submenu"&gt;&lt;/div&gt;
  				&lt;/div&gt;
  				
  				&lt;div id="content-wrapper"&gt;
              		&lt;div class="row"&gt;
  				&lt;div class="col-lg-12"&gt;
  					{% block titleBar %} {% endblock %}	
  					{% block content %} {% endblock %}
  				&lt;/div&gt;
  	            	&lt;/div&gt;
  				&lt;/div&gt;
  				
  	  		&lt;/div&gt;
  		&lt;/div&gt;
  	&lt;/div&gt;

  	&lt;footer id="footer-bar" class="row"&gt;
  	    &lt;div id="footer-copyright" class="col-xs-12"&gt;
  		{% block footer %} {% endblock %}
  		&lt;/div&gt;
  	&lt;/footer&gt;

  	{% block js %} {% endblock %}
  &lt;/body&gt;
  &lt;/html&gt;

</pre>
## ./app/home/view/homeBody.html

Kemudian mengisi block-block yang sudah ditempatkan di posisi masing-masing di atas digunakan template `[router-controller]Body.html`

Dalam contoh ini adalah aplikasi Home.

<pre>

{% extends "baseLayout.html" %}

{% block head %}
	{{ parent() }}
	{% include('baseHead.html') %}
{% endblock %}

{% block header %}
	{% include('baseHeader.html') %}
{% endblock %}

{% block sideNav %}
	{% include('baseSideNav.html') %}
{% endblock %}

{% block titleBar %}
	{% include('baseTitleBar.html') %}
{% endblock %}
	
{% block content %}
    {% for item in contents %}
       {% include(item) %}
	{% endfor %}
{% endblock %}
	
{% block footer %}
	{% include('baseFooter.html') %}
{% endblock %}

{% block js %}
	{{ parent() }}
	{% include('baseJS.html') %}
{% endblock %}
</pre>

File ini yang digunakan oleh masing-masing aplikasi untuk memilih tampilan apa saja yang ditampilkan secara spesifik sesuai aplikasi mereka. Disediakan template base untuk setiap block yang dapat diganti sesuai dengan keperluan masing-masing app.