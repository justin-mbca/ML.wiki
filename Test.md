<html>

<body>
<script>
function greetUser() {
  var username = prompt("Please enter your name:");
  if (username) {
    alert("Hello, " + username + "!");
  }
}
</script>

<button onclick="greetUser()">Click me to greet</button>
</body>
</html>