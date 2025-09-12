# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
## Overview
## Objectives
## Completing the lab
### Part 01 - Testing `grepper.php`

To start this lab, I created a new file which I named `grepper.php`, which I populated with the following code:

```
<form id="logform" method="post">
  <div>
      Search Term: <input type="text" name="search">
  <div>
  <div class="full-width"></br>
      <button type="submit">Search</button>
  </div>
</form>

<?php
if(isset($_POST['search'])) {
  $searchterm=$_POST['search'];
  echo "<div>";
  echo "<h1>Searchterm:" . $searchterm . "</h1>";
  echo "</div>";

  echo "<pre>";
  passthru("cat /usr/share/wordlists/rockyou.txt | grep " . $searchterm);
  echo "</pre>";
}
?>
```

<img src="https://github.com/user-attachments/assets/75977b2f-75d2-4475-b33a-79156c15a3c6" />

After this I started a web server within the folder I created my `grepper.php` file within by running the command `php -S 127.0.0.1:8000`. I then connected to my web server through the address `127.0.0.1:8000`, and tried searching for the term "strider". I took a screenshot of the results for my first deliverable.

<img src="https://github.com/user-attachments/assets/6a973663-9b0a-4159-bcdf-d28da8d05294" />
