<?php
include('login.php'); // Includes Login Script

if(isset($_SESSION['login_user'])){
header("location: index1.php");
}
?>
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8" />
  <title>Admin Login | Registration for GST</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
   <link href="css/login-form.css" rel="stylesheet">
  <link rel="stylesheet" href="css/style2.css" />
  <link href='http://fonts.googleapis.com/css?family=Montserrat:400,700' rel='stylesheet' type='text/css'>
  
   <link href="css/bootstrap.min.css" rel="stylesheet">
  <!-- remember, jQuery is completely optional -->
  <!-- <script type='text/javascript' src='js/jquery-1.11.1.min.js'></script> -->
  <script type='text/javascript' src='js/jquery.pg.js'></script>
  <script type='text/javascript' src='js/projectx-index.js'></script>
</head>

<body style="background-color:black;">

<div id="particles">
<div id="intro">

 <div class="container">
 

      <form class="form-signin" method="post" action="">
        <label for="inputEmail" class="sr-only">Email address</label>
        <input id="name" type="text" name="username" class="form-control" placeholder="Username" required autofocus>
        <label for="inputPassword" class="sr-only">Password</label>
        <input id="password" type="password" name="password" class="form-control" placeholder="Password" required>
       <button  class="btn btn-lg btn-success btn-block" name="submit" type="submit" value=" Login ">Sign In</button>
      </form>
    </div> <!-- /container -->
</div>
</div>
</body>
</html>
