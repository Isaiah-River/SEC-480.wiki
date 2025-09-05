```
mkdir file-inclusion
cd file-inclusion
nano index.php
```

Fill with the following content:

```
<a href="index.php?page=page1.html"><button>page1</button></a><br/>
<a href="index.php?page=page2.html"><button>page2</button></a><br/>
<a href="index.php?page=page3.html"><button>page3</button></a><br/>
<?php
$page = $_GET['page'];
echo "<div>";
if(isset($page))
{
 
  include("$page");
}
else
{
  echo "<p>select a page</p>";
}
echo "</div>";
?>
```

Save & quit

```
wget https://raw.githubusercontent.com/Isaiah-River/SEC-480/refs/heads/main/week2/file-inclusion/page1.html
wget https://raw.githubusercontent.com/Isaiah-River/SEC-480/refs/heads/main/week2/file-inclusion/page2.html
wget https://raw.githubusercontent.com/Isaiah-River/SEC-480/refs/heads/main/week2/file-inclusion/page3.html
php -S
```

Navigate to `127.0.0.1:9000`, here I ensured I was able to navigate to my pages. After this, I adjusted my url to serve the page `/etc/passwd` instead, I  took a screenshot for my first deliverable:


<img src="https://github.com/user-attachments/assets/c11ebf24-79d4-479a-8496-ded39af97f57" />

I then adjusted the url to server `/proc/version` instead, and took a screenshot for my second deliverable:

<img src="https://github.com/user-attachments/assets/5c6bd369-f940-4226-8234-e7790480afb5" />

```
cp page1.html rfi.html
cp /etc/php/8.4/cli/php.ini .

nano php.ini
```

Here I changed the `allow_url_include` flag to on.

<img  src="https://github.com/user-attachments/assets/0d72e814-9fe1-41c4-9c90-21ff7907af4b" />


