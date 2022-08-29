Welcome to the validation wiki!
<form action="" id="form">
        <label for="">Username<input type="Username" id="username"></label> <br>
        <label for="">Email<input type="email" id="email"></label> <br>
        <label for="">Password<input type="password" id="password"></label> <br>
        
        <button id="submit" onclick="btnSave">Submit</button>
        
        </form>
        <div id="result"></div> -->



let name = document.getElementById('username');
let email = document.getElementById('email');
let password = document.getElementById('password');
let btnSave = document.getElementById('btnSave');


function User(username,email,password){
  this.name = username;
  this.email = email;
  this.password = password;
  this.getUserData = () => {
      return ` ${this.username}`
      // return ` ${this.email}`
      // return ` ${this.password}`
  }
}

let UserData = () => {
  let data = new User(username.value,email.value,password.value);
   console.log(data);
   
}

 btnSave.AddEventLisener("click", Data);
