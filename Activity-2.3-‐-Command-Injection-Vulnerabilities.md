# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
## Overview
## Objectives
## Completing the lab
### Part 01 - 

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