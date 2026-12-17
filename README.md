<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#071b16">
<title>StoryVerse Easy Download</title>

<style>
:root{
  --bg:#071b16;
  --card:#102820;
  --card2:#16372c;
  --green:#20d47b;
  --purple:#8066ff;
  --white:#ffffff;
  --muted:#a8b9b0;
  --red:#ff5d69;
  --border:#28503f;
}

*{
  box-sizing:border-box;
  margin:0;
  padding:0;
}

body{
  background:var(--bg);
  color:var(--white);
  font-family:Arial,sans-serif;
  padding-bottom:85px;
}

header{
  background:#0b2119;
  padding:15px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:10px;
  flex-wrap:wrap;
  border-bottom:1px solid var(--border);
  position:sticky;
  top:0;
  z-index:100;
}

.logo{
  font-size:19px;
  font-weight:bold;
  color:var(--green);
}

button{
  border:none;
  border-radius:9px;
  padding:11px 15px;
  cursor:pointer;
  font-weight:bold;
}

.primary{
  background:var(--green);
  color:#062016;
}

.secondary{
  background:var(--purple);
  color:white;
}

.danger{
  background:var(--red);
  color:white;
}

.login-btn{
  background:var(--green);
  color:#062016;
  padding:10px 13px;
}

.container{
  max-width:1100px;
  margin:auto;
  padding:15px;
}

.section{
  display:none;
}

.section.active{
  display:block;
}

.hero{
  background:linear-gradient(135deg,#123d2c,#30215f);
  padding:30px 20px;
  border-radius:16px;
  margin:15px 0;
}

.hero h1{
  font-size:27px;
  margin-bottom:12px;
}

.hero p{
  color:#d0dfd7;
  line-height:1.6;
  margin-bottom:15px;
}

.grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(145px,1fr));
  gap:13px;
}

.card{
  background:var(--card);
  border:1px solid var(--border);
  border-radius:13px;
  padding:14px;
  margin-bottom:13px;
}

.card h3{
  margin-bottom:8px;
}

.card p{
  color:var(--muted);
  font-size:13px;
  line-height:1.5;
  margin-bottom:8px;
}

.card img{
  width:100%;
  border-radius:9px;
  object-fit:cover;
  margin-bottom:9px;
  max-height:220px;
}

input,select,textarea{
  width:100%;
  padding:13px;
  margin:7px 0 13px;
  border-radius:8px;
  border:1px solid var(--border);
  background:#081b14;
  color:white;
  outline:none;
}

textarea{
  min-height:90px;
  resize:vertical;
}

label{
  font-size:13px;
  color:var(--muted);
}

h2{
  margin:15px 0;
  color:var(--green);
}

h3{
  color:#fff;
}

a{
  color:var(--green);
}

.small{
  color:var(--muted);
  font-size:12px;
  line-height:1.5;
}

.status{
  display:inline-block;
  padding:5px 9px;
  background:#263c32;
  border-radius:20px;
  font-size:11px;
  margin:5px 0;
}

.preview{
  width:100%;
  max-width:100%;
  margin:10px 0;
}

.nav{
  position:fixed;
  bottom:0;
  left:0;
  width:100%;
  background:#0b2119;
  border-top:1px solid var(--border);
  display:flex;
  justify-content:space-around;
  padding:9px 3px;
  z-index:200;
}

.nav button{
  background:transparent;
  color:#b8c9bf;
  padding:7px 5px;
  font-size:11px;
}

.nav button.active{
  color:var(--green);
}

.hidden{
  display:none!important;
}

hr{
  border:0;
  border-top:1px solid var(--border);
  margin:15px 0;
}

.center{
  text-align:center;
}

@media(min-width:700px){
  .hero h1{font-size:36px}
  .container{padding:25px}
}
</style>
</head>

<body>

<header>
  <div class="logo">StoryVerse</div>

  <div id="loggedOutHeader">
    <button class="login-btn" onclick="showSection('account')">
      Login / Create Account
    </button>
  </div>

  <div id="loggedInHeader" class="hidden">
    <button class="secondary" onclick="showSection('account')">
      My Account
    </button>
  </div>
</header>

<div class="container">

<!-- HOME -->
<section id="home" class="section active">

  <div class="hero">
    <h1>Welcome to StoryVerse</h1>

    <p>
      Discover movies, explore music, connect with people,
      share your content and promote your business.
    </p>

    <button class="primary" onclick="showSection('movies')">
      Explore Movies
    </button>

    <button class="secondary" onclick="showSection('music')">
      Explore Music
    </button>

    <div id="homeLogin">
      <br>
      <button class="primary" onclick="showSection('account')">
        Login or Create Account
      </button>
    </div>
  </div>

  <h2>Explore StoryVerse</h2>

  <div class="grid">

    <div class="card" onclick="showSection('movies')">
      <h3>🎬 Movies</h3>
      <p>Discover movie listings.</p>
    </div>

    <div class="card" onclick="showSection('music')">
      <h3>🎵 Music</h3>
      <p>Discover songs and previews.</p>
    </div>

    <div class="card" onclick="showSection('community')">
      <h3>🌍 Community</h3>
      <p>Share your posts.</p>
    </div>

    <div class="card" onclick="showSection('upload')">
      <h3>📤 Submit Content</h3>
      <p>Submit content for approval.</p>
    </div>

    <div class="card" onclick="showSection('advertise')">
      <h3>📢 Advertise</h3>
      <p>Promote your business.</p>
    </div>

    <div class="card" onclick="showSection('payment')">
      <h3>💳 Payments</h3>
      <p>Make payments and upload proof.</p>
    </div>

  </div>
</section>


<!-- MOVIES -->
<section id="movies" class="section">

  <h2>🎬 Discover Movies</h2>

  <input id="movieSearch"
    placeholder="Search movies..."
    onkeydown="if(event.key==='Enter')searchMovies()">

  <button class="primary" onclick="searchMovies()">Search Movies</button>

  <div id="movieResults" class="grid"></div>

  <h2>Popular Movie Categories</h2>

  <div class="grid">
    <button class="secondary" onclick="movieCategory('Action')">Action</button>
    <button class="secondary" onclick="movieCategory('Comedy')">Comedy</button>
    <button class="secondary" onclick="movieCategory('Nollywood')">Nollywood</button>
    <button class="secondary" onclick="movieCategory('Drama')">Drama</button>
  </div>

</section>


<!-- MUSIC -->
<section id="music" class="section">

  <h2>🎵 Discover Music</h2>

  <input id="musicSearch"
    placeholder="Search songs or artists..."
    onkeydown="if(event.key==='Enter')searchMusic()">

  <button class="primary" onclick="searchMusic()">Search Music</button>

  <div id="musicResults" class="grid"></div>

  <h2>Music Categories</h2>

  <div class="grid">
    <button class="secondary" onclick="musicCategory('Afrobeats')">Afrobeats</button>
    <button class="secondary" onclick="musicCategory('Nigerian Gospel')">Gospel</button>
    <button class="secondary" onclick="musicCategory('Nigerian Music')">Nigerian Music</button>
  </div>

</section>


<!-- COMMUNITY -->
<section id="community" class="section">

  <h2>🌍 Community</h2>

  <div class="card">
    <h3>Create a Post</h3>

    <textarea id="postText"
      placeholder="What would you like to share?"></textarea>

    <label>Optional image or video</label>
    <input type="file" id="postFile"
      accept="image/*,video/*">

    <button class="primary" onclick="createPost()">
      Publish Post
    </button>
  </div>

  <h2>Community Posts</h2>

  <div id="postsList"></div>

</section>


<!-- CONTENT SUBMISSION -->
<section id="upload" class="section">

  <h2>📤 Submit Your Content</h2>

  <div class="card">

    <p>
      Submit content that you own or have permission to distribute.
      Submissions are reviewed before approval.
    </p>

    <label>Content Type</label>
    <select id="contentType">
      <option value="Movie">Movie</option>
      <option value="Music">Music</option>
    </select>

    <label>Title</label>
    <input id="contentTitle" placeholder="Content title">

    <label>Artist / Owner</label>
    <input id="contentOwner" placeholder="Artist or owner name">

    <label>Description</label>
    <textarea id="contentDescription"></textarea>

    <label>Audio or video file</label>
    <input type="file" id="contentFile"
      accept="audio/*,video/*">

    <label>Cover image (optional)</label>
    <input type="file" id="contentCover"
      accept="image/*">

    <label>
      <input type="checkbox" id="ownershipConfirm"
        style="width:auto">
      I own this content or have permission to submit it.
    </label>

    <br><br>

    <button class="primary" onclick="submitContent()">
      Submit for Approval
    </button>

  </div>

</section>


<!-- ADVERTISE -->
<section id="advertise" class="section">

  <h2>📢 Advertise With StoryVerse</h2>

  <p class="small">
    Choose your advertisement duration and submit your request.
    Your advertisement will only be activated after payment verification.
  </p>

  <div class="grid">

    <div class="card">
      <h3>1 Day</h3>
      <h2>₦1,000</h2>
      <button class="primary" onclick="selectAd(1,1000)">Select</button>
    </div>

    <div class="card">
      <h3>3 Days</h3>
      <h2>₦2,000</h2>
      <button class="primary" onclick="selectAd(3,2000)">Select</button>
    </div>

    <div class="card">
      <h3>7 Days</h3>
      <h2>₦5,000</h2>
      <button class="primary" onclick="selectAd(7,5000)">Select</button>
    </div>

    <div class="card">
      <h3>14 Days</h3>
      <h2>₦8,000</h2>
      <button class="primary" onclick="selectAd(14,8000)">Select</button>
    </div>

    <div class="card">
      <h3>30 Days</h3>
      <h2>₦15,000</h2>
      <button class="primary" onclick="selectAd(30,15000)">Select</button>
    </div>

  </div>

  <div id="adForm" class="card hidden">

    <h3>Advertisement Details</h3>

    <p id="selectedAdText"></p>

    <input id="adTitle" placeholder="Advertisement title">

    <textarea id="adDescription"
      placeholder="Advertisement description"></textarea>

    <input id="adLink"
      placeholder="Website link (https://...)">

    <button class="primary" onclick="submitAd()">
      Continue to Payment
    </button>

  </div>

</section>


<!-- PAYMENT -->
<section id="payment" class="section">

  <h2>💳 Payment</h2>

  <div class="card">

    <h3>OPay Payment Details</h3>

    <p>Bank: OPay</p>

    <p>Account Number:</p>

    <h2 id="accountNumber">6587578800</h2>

    <button class="secondary" onclick="copyAccount()">
      Copy Account Number
    </button>

    <p class="small">
      Before sending money, verify the beneficiary name displayed
      by OPay. Do not transfer if the beneficiary details are incorrect.
    </p>

  </div>

  <div class="card">

    <h3>Submit Payment Proof</h3>

    <label>Payment Service</label>

    <select id="paymentService">
      <option value="Advertisement">Advertisement</option>
      <option value="Sponsored Post">Sponsored Post</option>
      <option value="Featured Music">Featured Music</option>
      <option value="Featured Movie">Featured Movie</option>
      <option value="Premium Membership">Premium Membership</option>
    </select>

    <label>Amount (₦)</label>
    <input type="number" id="paymentAmount"
      placeholder="Enter amount">

    <label>Transaction Reference</label>
    <input id="transactionReference"
      placeholder="Enter transaction reference">

    <label>Payment Screenshot</label>
    <input type="file" id="paymentScreenshot"
      accept="image/*">

    <button class="primary" onclick="submitPayment()">
      Submit Payment Proof
    </button>

    <p class="small">
      Payment requests remain pending until an administrator
      verifies the transaction.
    </p>

  </div>

  <h2>My Payment History</h2>
  <div id="paymentHistory"></div>

</section>


<!-- ACCOUNT -->
<section id="account" class="section">

  <h2>👤 My Account</h2>

  <div id="loggedOutAccount">

    <div class="card">

      <h3>Create Account</h3>

      <input id="registerName"
        placeholder="Full name">

      <input id="registerEmail"
        type="email"
        placeholder="Email address">

      <input id="registerPassword"
        type="password"
        placeholder="Password (at least 6 characters)">

      <button class="primary" onclick="registerUser()">
        Create Account
      </button>

    </div>

    <div class="card">

      <h3>Login</h3>

      <input id="loginEmail"
        type="email"
        placeholder="Email address">

      <input id="loginPassword"
        type="password"
        placeholder="Password">

      <button class="secondary" onclick="loginUser()">
        Login
      </button>

    </div>

  </div>

  <div id="loggedInAccount" class="hidden">

    <div class="card">

      <h3>Welcome!</h3>

      <p id="accountName"></p>
      <p id="accountEmail"></p>

      <span class="status">Account Active</span>

      <hr>

      <button class="danger" onclick="logoutUser()">
        Logout
      </button>

    </div>

  </div>

  <p id="authMessage" class="small"></p>

</section>

</div>


<!-- BOTTOM NAVIGATION -->
<nav class="nav">

  <button class="active" onclick="showSection('home',this)">🏠<br>Home</button>

  <button onclick="showSection('movies',this)">🎬<br>Movies</button>

  <button onclick="showSection('music',this)">🎵<br>Music</button>

  <button onclick="showSection('community',this)">🌍<br>Community</button>

  <button onclick="showSection('account',this)">👤<br>Account</button>

</nav>


<script type="module">

import { initializeApp }
from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";

import {
  getAuth,
  createUserWithEmailAndPassword,
  signInWithEmailAndPassword,
  signOut,
  onAuthStateChanged,
  updateProfile
}
from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";

import {
  getFirestore,
  collection,
  addDoc,
  getDocs,
  query,
  orderBy,
  where,
  doc,
  setDoc,
  getDoc,
  serverTimestamp
}
from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

import {
  getStorage,
  ref,
  uploadBytes,
  getDownloadURL
}
from "https://www.gstatic.com/firebasejs/10.12.2/firebase-storage.js";


// YOUR UPDATED FIREBASE CONFIGURATION

const firebaseConfig = {
  apiKey: "AIzaSyCDvThkZnCJdZCFWLGi2t86S7L-61Wo0fU",
  authDomain: "storyverse-easy-download.firebaseapp.com",
  databaseURL: "https://storyverse-easy-download-default-rtdb.firebaseio.com",
  projectId: "storyverse-easy-download",
  storageBucket: "storyverse-easy-download.firebasestorage.app",
  messagingSenderId: "24987930547",
  appId: "1:24987930547:web:ca6128bfc461fc9f6b45c6",
  measurementId: "G-NVVYJH65JX"
};

const app = initializeApp(firebaseConfig);

const auth = getAuth(app);
const db = getFirestore(app);
const storage = getStorage(app);

let currentUser = null;
let selectedAd = null;


// HTML SAFETY

function escapeHTML(value){
  return String(value ?? "").replace(/[&<>"']/g, char => ({
    "&":"&amp;",
    "<":"&lt;",
    ">":"&gt;",
    '"':"&quot;",
    "'":"&#039;"
  })[char]);
}

function safeURL(value){
  try{
    const url = new URL(value);
    if(url.protocol === "https:" || url.protocol === "http:"){
      return url.href;
    }
  }catch(e){}
  return "";
}

function message(text){
  alert(text);
}

function requireLogin(){
  if(!currentUser){
    message("Please login or create an account first.");
    showSection("account");
    return false;
  }
  return true;
}

function checkFile(file, maxSize, allowed){
  if(!file) return true;

  if(file.size > maxSize){
    message("File is too large.");
    return false;
  }

  if(!allowed.some(type => file.type.startsWith(type))){
    message("This file type is not allowed.");
    return false;
  }

  return true;
}

async function uploadFile(file,path,maxSize,allowed){
  if(!checkFile(file,maxSize,allowed)){
    throw new Error("Invalid file.");
  }

  const fileRef = ref(storage,path);
  await uploadBytes(fileRef,file,{
    contentType:file.type
  });

  return await getDownloadURL(fileRef);
}


// NAVIGATION

window.showSection = function(id,button){

  document.querySelectorAll(".section")
    .forEach(section => section.classList.remove("active"));

  const target = document.getElementById(id);

  if(target){
    target.classList.add("active");
  }

  document.querySelectorAll(".nav button")
    .forEach(btn => btn.classList.remove("active"));

  if(button){
    button.classList.add("active");
  }

  window.scrollTo({top:0,behavior:"smooth"});

  if(id === "community") loadPosts();
  if(id === "payment") loadPaymentHistory();
};


// ACCOUNT REGISTRATION

window.registerUser = async function(){

  const name = document.getElementById("registerName").value.trim();
  const email = document.getElementById("registerEmail").value.trim();
  const password = document.getElementById("registerPassword").value;

  if(!name || !email || !password){
    return message("Please complete all registration fields.");
  }

  if(password.length < 6){
    return message("Password must contain at least 6 characters.");
  }

  try{

    const credential = await createUserWithEmailAndPassword(
      auth,email,password
    );

    await updateProfile(credential.user,{
      displayName:name
    });

    await setDoc(doc(db,"users",credential.user.uid),{
      uid:credential.user.uid,
      fullName:name,
      email:email,
      createdAt:serverTimestamp()
    });

    message("Account created successfully!");

  }catch(error){
    console.error(error);
    message("Registration failed: " + error.message);
  }

};


// ACCOUNT LOGIN

window.loginUser = async function(){

  const email = document.getElementById("loginEmail").value.trim();
  const password = document.getElementById("loginPassword").value;

  if(!email || !password){
    return message("Enter your email and password.");
  }

  try{

    await signInWithEmailAndPassword(auth,email,password);

    message("Login successful!");

  }catch(error){
    console.error(error);
    message("Login failed: " + error.message);
  }

};


// LOGOUT

window.logoutUser = async function(){

  try{
    await signOut(auth);
    message("You have logged out.");
    showSection("home");
  }catch(error){
    message(error.message);
  }

};


// AUTHENTICATION STATE

onAuthStateChanged(auth,async user => {

  currentUser = user;

  const loggedOutHeader = document.getElementById("loggedOutHeader");
  const loggedInHeader = document.getElementById("loggedInHeader");

  const loggedOutAccount = document.getElementById("loggedOutAccount");
  const loggedInAccount = document.getElementById("loggedInAccount");

  const homeLogin = document.getElementById("homeLogin");

  if(user){

    loggedOutHeader.classList.add("hidden");
    loggedInHeader.classList.remove("hidden");

    loggedOutAccount.classList.add("hidden");
    loggedInAccount.classList.remove("hidden");

    homeLogin.classList.add("hidden");

    let name = user.displayName || "StoryVerse User";

    try{
      const userDoc = await getDoc(doc(db,"users",user.uid));
      if(userDoc.exists()){
        name = userDoc.data().fullName || name;
      }
    }catch(error){
      console.error(error);
    }

    document.getElementById("accountName").textContent =
      "Name: " + name;

    document.getElementById("accountEmail").textContent =
      "Email: " + user.email;

    loadPaymentHistory();

  }else{

    loggedOutHeader.classList.remove("hidden");
    loggedInHeader.classList.add("hidden");

    loggedOutAccount.classList.remove("hidden");
    loggedInAccount.classList.add("hidden");

    homeLogin.classList.remove("hidden");

    document.getElementById("accountName").textContent = "";
    document.getElementById("accountEmail").textContent = "";

    document.getElementById("paymentHistory").innerHTML = "";

  }

});


// MOVIE SEARCH

async function searchApple(term,media){

  const url =
    "https://itunes.apple.com/search?term=" +
    encodeURIComponent(term) +
    "&media=" + media +
    "&country=ng&limit=20";

  const response = await fetch(url);

  if(!response.ok){
    throw new Error("Search service unavailable.");
  }

  return await response.json();
}

window.searchMovies = async function(){

  const term = document.getElementById("movieSearch").value.trim();

  if(!term) return message("Enter a movie name.");

  const box = document.getElementById("movieResults");
  box.innerHTML = "<p>Searching movies...</p>";

  try{

    const data = await searchApple(term,"movie");

    displayMovies(data.results || []);

  }catch(error){
    box.innerHTML = "<p>Unable to load movies. Try again.</p>";
  }

};

window.movieCategory = async function(category){

  document.getElementById("movieSearch").value = category;

  const box = document.getElementById("movieResults");
  box.innerHTML = "<p>Loading...</p>";

  try{
    const data = await searchApple(category,"movie");
    displayMovies(data.results || []);
  }catch(error){
    box.innerHTML = "<p>Unable to load movies.</p>";
  }

};

function displayMovies(results){

  const box = document.getElementById("movieResults");

  if(!results.length){
    box.innerHTML = "<p>No movie results found.</p>";
    return;
  }

  box.innerHTML = results.map(movie => {

    const image = escapeHTML(movie.artworkUrl100 || "");
    const title = escapeHTML(movie.trackName || "Movie");
    const description = escapeHTML(movie.longDescription || movie.shortDescription || "Movie listing.");

    const link = safeURL(movie.trackViewUrl);

    return `
      <div class="card">
        ${image ? `<img src="${image}" alt="">` : ""}
        <h3>${title}</h3>
        <p>${description}</p>
        ${link ? `<a href="${link}" target="_blank" rel="noopener">View Movie Listing</a>` : ""}
      </div>
    `;

  }).join("");

}


// MUSIC SEARCH

window.searchMusic = async function(){

  const term = document.getElementById("musicSearch").value.trim();

  if(!term) return message("Enter a song or artist.");

  const box = document.getElementById("musicResults");
  box.innerHTML = "<p>Searching music...</p>";

  try{

    const data = await searchApple(term,"music");

    displayMusic(data.results || []);

  }catch(error){
    box.innerHTML = "<p>Unable to load music.</p>";
  }

};

window.musicCategory = async function(category){

  document.getElementById("musicSearch").value = category;

  const box = document.getElementById("musicResults");
  box.innerHTML = "<p>Loading...</p>";

  try{
    const data = await searchApple(category,"music");
    displayMusic(data.results || []);
  }catch(error){
    box.innerHTML = "<p>Unable to load music.</p>";
  }

};

function displayMusic(results){

  const box = document.getElementById("musicResults");

  if(!results.length){
    box.innerHTML = "<p>No music results found.</p>";
    return;
  }

  box.innerHTML = results.map(song => {

    const image = escapeHTML(song.artworkUrl100 || "");
    const title = escapeHTML(song.trackName || "Song");
    const artist = escapeHTML(song.artistName || "Unknown artist");

    const preview = safeURL(song.previewUrl);
    const listing = safeURL(song.trackViewUrl);

    return `
      <div class="card">
        ${image ? `<img src="${image}" alt="">` : ""}
        <h3>${title}</h3>
        <p>${artist}</p>

        ${preview ? `
          <audio controls class="preview">
            <source src="${preview}">
          </audio>
        ` : "<p>No preview available.</p>"}

        ${listing ? `<a href="${listing}" target="_blank" rel="noopener">View Music Listing</a>` : ""}
      </div>
    `;

  }).join("");

}


// CREATE COMMUNITY POST

window.createPost = async function(){

  if(!requireLogin()) return;

  const text = document.getElementById("postText").value.trim();
  const file = document.getElementById("postFile").files[0];

  if(!text && !file){
    return message("Write something or select a file.");
  }

  if(file && !checkFile(file,100*1024*1024,["image/","video/"])){
    return;
  }

  try{

    let fileURL = "";

    if(file){
      fileURL = await uploadFile(
        file,
        `posts/${currentUser.uid}/${Date.now()}_${file.name}`,
        100*1024*1024,
        ["image/","video/"]
      );
    }

    await addDoc(collection(db,"posts"),{
      uid:currentUser.uid,
      author:currentUser.displayName || currentUser.email,
      text:text,
      fileURL:fileURL,
      fileType:file ? file.type : "",
      status:"published",
      createdAt:serverTimestamp()
    });

    document.getElementById("postText").value = "";
    document.getElementById("postFile").value = "";

    message("Post published successfully!");

    loadPosts();

  }catch(error){
    console.error(error);
    message("Post failed: " + error.message);
  }

};


// LOAD COMMUNITY POSTS

window.loadPosts = async function(){

  const box = document.getElementById("postsList");

  box.innerHTML = "<p>Loading posts...</p>";

  try{

    const q = query(
      collection(db,"posts"),
      orderBy("createdAt","desc")
    );

    const snapshot = await getDocs(q);

    if(snapshot.empty){
      box.innerHTML = "<p>No community posts yet.</p>";
      return;
    }

    box.innerHTML = snapshot.docs.map(document => {

      const post = document.data();

      const text = escapeHTML(post.text || "");
      const author = escapeHTML(post.author || "StoryVerse User");
      const url = safeURL(post.fileURL || "");

      let media = "";

      if(url && (post.fileType || "").startsWith("image/")){
        media = `<img src="${url}" alt="">`;
      }else if(url && (post.fileType || "").startsWith("video/")){
        media = `<video controls class="preview" src="${url}"></video>`;
      }

      return `
        <div class="card">
          <h3>${author}</h3>
          <p>${text}</p>
          ${media}
        </div>
      `;

    }).join("");

  }catch(error){
    console.error(error);
    box.innerHTML = "<p>Unable to load community posts.</p>";
  }

};


// CONTENT SUBMISSION

window.submitContent = async function(){

  if(!requireLogin()) return;

  const type = document.getElementById("contentType").value;
  const title = document.getElementById("contentTitle").value.trim();
  const owner = document.getElementById("contentOwner").value.trim();
  const description = document.getElementById("contentDescription").value.trim();

  const file = document.getElementById("contentFile").files[0];
  const cover = document.getElementById("contentCover").files[0];

  const confirmed = document.getElementById("ownershipConfirm").checked;

  if(!title || !owner || !file){
    return message("Complete the required content fields.");
  }

  if(!confirmed){
    return message("Confirm that you own or have permission to submit this content.");
  }

  if(!checkFile(file,100*1024*1024,["audio/","video/"])){
    return;
  }

  if(cover && !checkFile(cover,10*1024*1024,["image/"])){
    return;
  }

  try{

    const fileURL = await uploadFile(
      file,
      `submissions/${currentUser.uid}/${Date.now()}_${file.name}`,
      100*1024*1024,
      ["audio/","video/"]
    );

    let coverURL = "";

    if(cover){
      coverURL = await uploadFile(
        cover,
        `submission-covers/${currentUser.uid}/${Date.now()}_${cover.name}`,
        10*1024*1024,
        ["image/"]
      );
    }

    await addDoc(collection(db,"submissions"),{
      uid:currentUser.uid,
      type:type,
      title:title,
      owner:owner,
      description:description,
      fileURL:fileURL,
      coverURL:coverURL,
      status:"pending",
      createdAt:serverTimestamp()
    });

    message("Your content has been submitted for approval.");

    document.getElementById("contentTitle").value = "";
    document.getElementById("contentOwner").value = "";
    document.getElementById("contentDescription").value = "";
    document.getElementById("contentFile").value = "";
    document.getElementById("contentCover").value = "";
    document.getElementById("ownershipConfirm").checked = false;

  }catch(error){
    console.error(error);
    message("Submission failed: " + error.message);
  }

};


// ADVERTISEMENT SELECTION

window.selectAd = function(days,amount){

  selectedAd = {days,amount};

  document.getElementById("selectedAdText").textContent =
    days + " days advertisement - ₦" + amount.toLocaleString();

  document.getElementById("adForm").classList.remove("hidden");

  document.getElementById("paymentAmount").value = amount;

  document.getElementById("paymentService").value = "Advertisement";

};


// ADVERTISEMENT REQUEST

window.submitAd = async function(){

  if(!requireLogin()) return;

  if(!selectedAd){
    return message("Select an advertisement package.");
  }

  const title = document.getElementById("adTitle").value.trim();
  const description = document.getElementById("adDescription").value.trim();
  const link = document.getElementById("adLink").value.trim();

  if(!title || !description || !link){
    return message("Complete all advertisement details.");
  }

  const safeLink = safeURL(link);

  if(!safeLink){
    return message("Enter a valid website link beginning with http:// or https://");
  }

  try{

    const ad = await addDoc(collection(db,"advertisements"),{
      uid:currentUser.uid,
      title:title,
      description:description,
      link:safeLink,
      days:selectedAd.days,
      amount:selectedAd.amount,
      status:"awaiting_payment",
      createdAt:serverTimestamp()
    });

    document.getElementById("paymentAmount").value = selectedAd.amount;
    document.getElementById("paymentService").value = "Advertisement";

    message("Advertisement request created. Please complete payment and submit proof.");

    showSection("payment");

  }catch(error){
    console.error(error);
    message("Advertisement request failed: " + error.message);
  }

};


// COPY OPay ACCOUNT

window.copyAccount = async function(){

  try{
    await navigator.clipboard.writeText("6587578800");
    message("OPay account number copied.");
  }catch(error){
    message("Account number: 6587578800");
  }

};


// SUBMIT PAYMENT

window.submitPayment = async function(){

  if(!requireLogin()) return;

  const service = document.getElementById("paymentService").value;

  const amount = Number(
    document.getElementById("paymentAmount").value
  );

  const reference = document.getElementById("transactionReference").value.trim();

  const screenshot = document.getElementById("paymentScreenshot").files[0];

  if(!amount || amount <= 0 || !reference || !screenshot){
    return message("Enter the amount, reference and screenshot.");
  }

  if(!checkFile(screenshot,10*1024*1024,["image/"])){
    return;
  }

  try{

    const screenshotURL = await uploadFile(
      screenshot,
      `payment-proofs/${currentUser.uid}/${Date.now()}_${screenshot.name}`,
      10*1024*1024,
      ["image/"]
    );

    await addDoc(collection(db,"payments"),{
      uid:currentUser.uid,
      service:service,
      amount:amount,
      reference:reference,
      screenshotURL:screenshotURL,
      status:"pending",
      createdAt:serverTimestamp()
    });

    message("Payment proof submitted. Await admin verification.");

    document.getElementById("paymentAmount").value = "";
    document.getElementById("transactionReference").value = "";
    document.getElementById("paymentScreenshot").value = "";

    loadPaymentHistory();

  }catch(error){
    console.error(error);
    message("Payment submission failed: " + error.message);
  }

};


// PAYMENT HISTORY

window.loadPaymentHistory = async function(){

  const box = document.getElementById("paymentHistory");

  if(!currentUser){
    box.innerHTML = "";
    return;
  }

  box.innerHTML = "<p>Loading payment history...</p>";

  try{

    const q = query(
      collection(db,"payments"),
      where("uid","==",currentUser.uid)
    );

    const snapshot = await getDocs(q);

    if(snapshot.empty){
      box.innerHTML = "<p>No payment records found.</p>";
      return;
    }

    const records = snapshot.docs.map(d => d.data());

    records.sort((a,b) => {
      const dateA = a.createdAt?.toMillis?.() || 0;
      const dateB = b.createdAt?.toMillis?.() || 0;
      return dateB-dateA;
    });

    box.innerHTML = records.map(payment => {

      return `
        <div class="card">
          <h3>${escapeHTML(payment.service)}</h3>
          <p>Amount: ₦${Number(payment.amount).toLocaleString()}</p>
          <p>Reference: ${escapeHTML(payment.reference)}</p>
          <span class="status">${escapeHTML(payment.status)}</span>
        </div>
      `;

    }).join("");

  }catch(error){
    console.error(error);
    box.innerHTML = "<p>Unable to load payment history.</p>";
  }

};

</script>

</body>
</html>
