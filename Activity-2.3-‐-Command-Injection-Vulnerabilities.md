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

### Part 02 - Exploiting `grepper.php`

After this I attempted to execute a command through the my input into `grepper.php`. To do so I ran the query for `balrog; whoami; date; echo ":^)"` This first greps for passwords with balrog, but then the command is broken and the `whoami; date; echo ":^)"` commands are ran. I took a screenshot for my second deliverable:

<img width="814" height="517" alt="{C636F98F-C859-44C7-8D06-F1B3D925D3DC}" src="https://github.com/user-attachments/assets/94c9e80c-cc84-4fa8-962a-8033141ac71d" />

Additionally I would of been able to execute a command by piping on another command such as querying for `| whoami; date; echo "This has been piped on".

<img width="1081" height="128" alt="{3EAB2225-E0C7-4412-8DC7-AD3DC8CDA8FE}" src="https://github.com/user-attachments/assets/697f0cb1-1b9c-42c2-b5ad-42423ee374db" />


