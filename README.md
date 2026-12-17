<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101827">
<title>StoryVerse Easy Download</title>

<style>
:root{
 --bg:#0b1220;
 --card:#172235;
 --card2:#202e43;
 --primary:#7657ff;
 --green:#20d47b;
 --white:#fff;
 --muted:#aab6c8;
 --red:#ff5b65;
}

*{
 box-sizing:border-box;
 margin:0;
 padding:0;
 font-family:Arial,sans-serif;
}

body{
 background:var(--bg);
 color:var(--white);
 padding-bottom:85px;
}

header{
 background:#111c2e;
 padding:15px;
 display:flex;
 align-items:center;
 justify-content:space-between;
 gap:10px;
 position:sticky;
 top:0;
 z-index:10;
 box-shadow:0 3px 15px #0005;
}

.logo{
 font-size:20px;
 font-weight:bold;
 color:var(--green);
}

.header-right{
 display:flex;
 align-items:center;
 gap:8px;
}

button{
 border:0;
 border-radius:9px;
 padding:11px 15px;
 font-weight:bold;
 cursor:pointer;
}

.primary{
 background:var(--primary);
 color:white;
}

.green{
 background:var(--green);
 color:#06150d;
}

.danger{
 background:var(--red);
 color:white;
}

.secondary{
 background:var(--card2);
 color:white;
}

input,textarea,select{
 width:100%;
 padding:13px;
 border-radius:9px;
 border:1px solid #34445c;
 background:#101c2d;
 color:white;
 margin:7px 0 13px;
 outline:none;
}

input[type="checkbox"]{
 width:auto;
}

textarea{
 min-height:100px;
 resize:vertical;
}

.container{
 width:100%;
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

h2{
 margin:15px 0;
 font-size:21px;
}

h3{
 margin-bottom:8px;
}

p{
 color:var(--muted);
 line-height:1.5;
}

.small{
 font-size:12px;
 color:var(--muted);
}

.hero{
 background:linear-gradient(135deg,#38268e,#116c59);
 padding:25px;
 border-radius:16px;
 margin:15px 0;
}

.hero h1{
 font-size:26px;
 margin-bottom:10px;
}

.grid{
 display:grid;
 grid-template-columns:repeat(auto-fill,minmax(145px,1fr));
 gap:13px;
}

.card{
 background:var(--card);
 padding:12px;
 border-radius:13px;
 overflow:hidden;
}

.media-card img{
 width:100%;
 height:190px;
 object-fit:cover;
 border-radius:9px;
 background:#263449;
}

.media-card h3{
 font-size:14px;
 margin:9px 0 5px;
}

.media-card p{
 font-size:12px;
}

.media-card button{
 width:100%;
 margin-top:7px;
 font-size:12px;
}

audio{
 width:100%;
 margin-top:8px;
}

.nav{
 position:fixed;
 bottom:0;
 left:0;
 width:100%;
 background:#111c2e;
 display:flex;
 justify-content:flex-start;
 overflow-x:auto;
 padding:9px 3px;
 z-index:20;
 border-top:1px solid #34445c;
}

.nav button{
 background:transparent;
 color:#b9c5d8;
 padding:8px 10px;
 font-size:11px;
 min-width:68px;
}

.nav button.active{
 color:var(--green);
}

.form-box{
 background:var(--card);
 padding:17px;
 border-radius:13px;
 margin:15px 0;
}

.status{
 padding:5px 9px;
 border-radius:20px;
 display:inline-block;
 background:#34445c;
 font-size:11px;
 margin-top:7px;
}

.post{
 background:var(--card);
 padding:15px;
 border-radius:12px;
 margin:12px 0;
}

.post img,.post video{
 width:100%;
 max-height:350px;
 object-fit:contain;
 margin-top:10px;
 border-radius:9px;
}

.hidden{
 display:none!important;
}

.empty{
 text-align:center;
 padding:25px;
 color:var(--muted);
}

.notice{
 background:#263b35;
 border-left:4px solid var(--green);
 padding:12px;
 border-radius:8px;
 margin:12px 0;
 font-size:13px;
}

hr{
 border:0;
 border-top:1px solid #34445c;
 margin:15px 0;
}

@media(min-width:700px){
 .grid{
  grid-template-columns:repeat(auto-fill,minmax(180px,1fr));
 }
}
</style>
</head>

<body>

<header>

 <div class="logo">StoryVerse</div>

 <div class="header-right">

  <span id="accountStatus" class="small">
   Not logged in
  </span>

  <button id="authButton"
   class="green"
   onclick="openAccount()">
   Login / Register
  </button>

 </div>

</header>

<div class="container">

<!-- HOME -->
<section id="home" class="section active">

 <div class="hero">

  <h1>Welcome to StoryVerse</h1>

  <p>
   Discover movies, music, entertainment and connect with people.
  </p>

  <br>

  <button class="green"
   onclick="showSection('movies')">
   Explore Movies
  </button>

  <button class="secondary"
   onclick="showSection('music')">
   Explore Music
  </button>

  <br><br>

  <button class="primary"
   onclick="openAccount()">
   Join StoryVerse
  </button>

 </div>

 <div class="notice">
  Discover entertainment, share your posts and promote your business on StoryVerse.
 </div>

 <h2>Featured Movies</h2>

 <div id="homeMovies" class="grid">
  <div class="empty">Loading movies...</div>
 </div>

 <h2>Featured Music</h2>

 <div id="homeMusic" class="grid">
  <div class="empty">Loading music...</div>
 </div>

 <h2>Community</h2>

 <button class="primary"
  onclick="showSection('community')">
  Visit Community
 </button>

</section>


<!-- MOVIES -->
<section id="movies" class="section">

 <h2>🎬 Discover Movies</h2>

 <p>Search movies automatically without entering an API key.</p>

 <input id="movieSearch"
  placeholder="Search movie title..."
  onkeydown="if(event.key==='Enter')searchMovies()">

 <button class="primary" onclick="searchMovies()">
  Search Movies
 </button>

 <button class="secondary" onclick="loadMovies()">
  Discover Movies
 </button>

 <div id="movieResults" class="grid"
  style="margin-top:15px">

  <div class="empty">Loading movies...</div>

 </div>

 <p class="small" style="margin-top:15px">
  Movie information, previews where available, and store links are supplied by Apple's public search catalogue.
 </p>

</section>


<!-- MUSIC -->
<section id="music" class="section">

 <h2>🎵 Discover Music</h2>

 <p>Find songs, artists, album covers and available previews.</p>

 <input id="musicSearch"
  placeholder="Search song or artist..."
  onkeydown="if(event.key==='Enter')searchMusic()">

 <button class="primary" onclick="searchMusic()">
  Search Music
 </button>

 <button class="secondary" onclick="loadMusic()">
  Discover Music
 </button>

 <div id="musicResults" class="grid"
  style="margin-top:15px">

  <div class="empty">Loading music...</div>

 </div>

 <p class="small" style="margin-top:15px">
  Music previews and artwork promote their corresponding Apple Music listings.
 </p>

</section>


<!-- COMMUNITY -->
<section id="community" class="section">

 <h2>🌍 Community Posts</h2>

 <div id="postLoginNotice" class="notice">
  Login or create an account to publish a community post.
  <br><br>

  <button class="green" onclick="openAccount()">
   Login / Create Account
  </button>
 </div>

 <div id="postForm" class="form-box hidden">

  <h3>Create a Post</h3>

  <textarea id="postText"
   placeholder="What's on your mind?"></textarea>

  <label>Attach image or video (optional)</label>

  <input type="file"
   id="postFile"
   accept="image/*,video/*">

  <button class="green" onclick="createPost()">
   Publish Post
  </button>

 </div>

 <div id="postsList">
  <div class="empty">Loading posts...</div>
 </div>

</section>


<!-- UPLOAD -->
<section id="upload" class="section">

 <h2>📤 Submit Your Content</h2>

 <p>
  Submit movies or music that you own or have permission to distribute.
 </p>

 <div id="uploadLoginNotice" class="notice">

  Login to submit your movie or music.

  <br><br>

  <button class="green" onclick="openAccount()">
   Login / Register
  </button>

 </div>

 <div class="form-box">

  <h3>Content Submission</h3>

  <label>Content Type</label>

  <select id="contentType">
   <option value="Movie">Movie</option>
   <option value="Music">Music</option>
  </select>

  <label>Title</label>

  <input id="contentTitle"
   placeholder="Enter movie or song title">

  <label>Artist / Owner</label>

  <input id="contentArtist"
   placeholder="Artist or content owner">

  <label>Description</label>

  <textarea id="contentDescription"
   placeholder="Describe your content"></textarea>

  <label>Upload file</label>

  <input type="file"
   id="contentFile"
   accept="video/*,audio/*">

  <label>Poster / Cover Image (optional)</label>

  <input type="file"
   id="contentCover"
   accept="image/*">

  <label>
   <input type="checkbox" id="rightsConfirm">
   I own this content or have permission to distribute it.
  </label>

  <br><br>

  <button class="green" onclick="submitContent()">
   Submit for Approval
  </button>

 </div>

 <div class="notice">
  Your submission will remain pending until an administrator reviews it.
 </div>

</section>


<!-- ADVERTISING -->
<section id="advertise" class="section">

 <h2>📢 Advertise on StoryVerse</h2>

 <p>
  Promote your business, product, service or website to StoryVerse visitors.
 </p>

 <div class="form-box">

  <h3>Advertisement Packages</h3>

  <div class="card">
   <p>1 Day Advertisement</p>
   <h3>₦1,000</h3>
  </div>

  <br>

  <div class="card">
   <p>3 Days Advertisement</p>
   <h3>₦2,000</h3>
  </div>

  <br>

  <div class="card">
   <p>7 Days Advertisement</p>
   <h3>₦5,000</h3>
  </div>

  <br>

  <div class="card">
   <p>14 Days Advertisement</p>
   <h3>₦8,000</h3>
  </div>

  <br>

  <div class="card">
   <p>30 Days Advertisement</p>
   <h3>₦15,000</h3>
  </div>

 </div>

 <div class="form-box">

  <h3>Submit Advertisement</h3>

  <div id="adLoginNotice" class="notice">
   Login to advertise on StoryVerse.

   <br><br>

   <button class="green" onclick="openAccount()">
    Login / Register
   </button>
  </div>

  <label>Business / Advertisement Name</label>

  <input id="adName"
   placeholder="Enter business name">

  <label>Advertisement Description</label>

  <textarea id="adDescription"
   placeholder="Describe your advertisement"></textarea>

  <label>Website or WhatsApp Link</label>

  <input id="adLink"
   placeholder="https://...">

  <label>Choose Package</label>

  <select id="adPackage">

   <option value="1 Day - ₦1,000" data-amount="1000">
    1 Day - ₦1,000
   </option>

   <option value="3 Days - ₦2,000" data-amount="2000">
    3 Days - ₦2,000
   </option>

   <option value="7 Days - ₦5,000" data-amount="5000">
    7 Days - ₦5,000
   </option>

   <option value="14 Days - ₦8,000" data-amount="8000">
    14 Days - ₦8,000
   </option>

   <option value="30 Days - ₦15,000" data-amount="15000">
    30 Days - ₦15,000
   </option>

  </select>

  <button class="green" onclick="submitAd()">
   Continue to Payment
  </button>

 </div>

</section>


<!-- PAYMENT -->
<section id="payment" class="section">

 <h2>💳 Payments</h2>

 <div class="form-box">

  <h3>OPay Payment Details</h3>

  <div class="notice">
   Make your payment to the account below.
  </div>

  <p>Bank: OPay</p>

  <h2 style="color:var(--green)">
   6587578800
  </h2>

  <button class="secondary" onclick="copyAccount()">
   Copy Account Number
  </button>

  <p class="small">
   Verify the beneficiary name displayed by OPay before sending money.
  </p>

 </div>

 <div class="form-box">

  <h3>Submit Payment Proof</h3>

  <label>Payment For</label>

  <select id="paymentService">

   <option value="Advertisement">Advertisement</option>

   <option value="Sponsored Post">Sponsored Post</option>

   <option value="Featured Music">Featured Music</option>

   <option value="Featured Movie">Featured Movie</option>

   <option value="Premium Membership">Premium Membership</option>

  </select>

  <label>Amount Paid (₦)</label>

  <input id="paymentAmount"
   type="number"
   min="1"
   placeholder="Enter amount paid">

  <label>Transaction Reference</label>

  <input id="paymentReference"
   placeholder="Enter transaction reference">

  <label>Upload Payment Screenshot</label>

  <input type="file"
   id="paymentFile"
   accept="image/*">

  <button class="green" onclick="submitPayment()">
   Submit Payment Proof
  </button>

 </div>

 <h3>My Payment Records</h3>

 <div id="paymentHistory">
  <p class="empty">Login to view your payment records.</p>
 </div>

</section>


<!-- ACCOUNT -->
<section id="account" class="section">

 <h2>👤 My Account</h2>

 <div id="authForms">

  <div class="form-box">

   <h3>Create Account</h3>

   <input id="registerName"
    placeholder="Your full name">

   <input id="registerEmail"
    type="email"
    placeholder="Email address">

   <input id="registerPassword"
    type="password"
    placeholder="Create password">

   <button class="green" onclick="registerUser()">
    Create Account
   </button>

  </div>

  <div class="form-box">

   <h3>Already Have an Account?</h3>

   <input id="loginEmail"
    type="email"
    placeholder="Email address">

   <input id="loginPassword"
    type="password"
    placeholder="Password">

   <button class="primary" onclick="loginUser()">
    Login
   </button>

  </div>

 </div>

 <div id="loggedAccount" class="form-box hidden">

  <h3>Account Details</h3>

  <p id="userName"></p>

  <p id="userEmail"></p>

  <br>

  <button class="danger" onclick="logoutUser()">
   Logout
  </button>

 </div>

</section>

</div>


<!-- BOTTOM NAVIGATION -->
<nav class="nav">

 <button class="active"
  onclick="showSection('home',this)">
  🏠<br>Home
 </button>

 <button onclick="showSection('movies',this)">
  🎬<br>Movies
 </button>

 <button onclick="showSection('music',this)">
  🎵<br>Music
 </button>

 <button onclick="showSection('community',this)">
  🌍<br>Community
 </button>

 <button onclick="showSection('upload',this)">
  📤<br>Upload
 </button>

 <button onclick="showSection('advertise',this)">
  📢<br>Advertise
 </button>

 <button onclick="showSection('payment',this)">
  💳<br>Payment
 </button>

 <button onclick="showSection('account',this)">
  👤<br>Account
 </button>

</nav>


<script type="module">

import { initializeApp }
from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";

import {
 getAuth,
 createUserWithEmailAndPassword,
 signInWithEmailAndPassword,
 signOut,
 onAuthStateChanged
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


/* FIREBASE CONFIG */

const firebaseConfig = {
 apiKey: "AIzaSyCDvThkZnCJdZCFWLG2i86S7L-61Wo0fU",
 authDomain: "storyverse-easy-download.firebaseapp.com",
 projectId: "storyverse-easy-download",
 storageBucket: "storyverse-easy-download.firebasestorage.app",
 messagingSenderId: "24987930547",
 appId: "1:24987930547:web:9f3e65df30f333f06b45c6",
 measurementId: "G-8DL6LTEECL"
};

const app = initializeApp(firebaseConfig);

const auth = getAuth(app);

const db = getFirestore(app);

const storage = getStorage(app);

let currentUser = null;

let pendingAdId = null;


/* GENERAL FUNCTIONS */

window.showSection = function(id,button){

 document.querySelectorAll(".section").forEach(s=>{
  s.classList.remove("active");
 });

 document.getElementById(id).classList.add("active");

 document.querySelectorAll(".nav button").forEach(b=>{
  b.classList.remove("active");
 });

 const navButton = button ||
  [...document.querySelectorAll(".nav button")]
  .find(b=>b.getAttribute("onclick")?.includes("'"+id+"'"));

 if(navButton) navButton.classList.add("active");

 window.scrollTo(0,0);

 if(id==="payment") loadPaymentHistory();

 if(id==="community") loadPosts();

};

window.openAccount = function(){

 showSection("account");

 if(currentUser){

  document.getElementById("loggedAccount").scrollIntoView({
   behavior:"smooth"
  });

 }else{

  document.getElementById("authForms").scrollIntoView({
   behavior:"smooth"
  });

 }

};

function escapeHTML(value=""){

 return String(value).replace(/[&<>"']/g,function(char){

  return {
   "&":"&amp;",
   "<":"&lt;",
   ">":"&gt;",
   '"':"&quot;",
   "'":"&#039;"
  }[char];

 });

}

function message(text){

 alert(text);

}

function requireLogin(){

 if(!currentUser){

  message("Please create an account or login first.");

  openAccount();

  return false;

 }

 return true;

}

async function uploadFile(file,path){

 if(!file) return "";

 if(file.size > 100 * 1024 * 1024){

  throw new Error("File is too large. Maximum allowed size is 100MB.");

 }

 const fileRef = ref(storage,path);

 await uploadBytes(fileRef,file);

 return await getDownloadURL(fileRef);

}


/* AUTHENTICATION */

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

  const result = await createUserWithEmailAndPassword(
   auth,email,password
  );

  await setDoc(doc(db,"users",result.user.uid),{

   uid:result.user.uid,

   name:name,

   email:email,

   createdAt:serverTimestamp()

  });

  message("Registration successful!");

 }catch(error){

  message(error.message);

 }

};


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

  message(error.message);

 }

};


window.logoutUser = async function(){

 try{

  await signOut(auth);

  message("You have logged out.");

 }catch(error){

  message(error.message);

 }

};


onAuthStateChanged(auth,async user=>{

 currentUser = user;

 const status = document.getElementById("accountStatus");

 const authButton = document.getElementById("authButton");

 if(user){

  status.textContent = "Logged in";

  authButton.textContent = "My Account";

  document.getElementById("authForms").classList.add("hidden");

  document.getElementById("loggedAccount").classList.remove("hidden");

  document.getElementById("postForm").classList.remove("hidden");

  document.getElementById("postLoginNotice").classList.add("hidden");

  document.getElementById("uploadLoginNotice").classList.add("hidden");

  document.getElementById("adLoginNotice").classList.add("hidden");

  document.getElementById("userEmail").textContent =
   "Email: "+(user.email || "");

  try{

   const userDoc = await getDocs(
    query(
     collection(db,"users"),
     where("uid","==",user.uid)
    )
   );

   if(!userDoc.empty){

    document.getElementById("userName").textContent =
     "Name: "+(userDoc.docs[0].data().name || "User");

   }

  }catch(error){

   console.log(error);

  }

  loadPaymentHistory();

 }else{

  status.textContent = "Not logged in";

  authButton.textContent = "Login / Register";

  document.getElementById("authForms").classList.remove("hidden");

  document.getElementById("loggedAccount").classList.add("hidden");

  document.getElementById("postForm").classList.add("hidden");

  document.getElementById("postLoginNotice").classList.remove("hidden");

  document.getElementById("uploadLoginNotice").classList.remove("hidden");

  document.getElementById("adLoginNotice").classList.remove("hidden");

  document.getElementById("userName").textContent = "";

  document.getElementById("userEmail").textContent = "";

  document.getElementById("paymentHistory").innerHTML =
   '<p class="empty">Login to view your payment records.</p>';

 }

});


/* MOVIE DISCOVERY */

function movieCard(movie){

 const title = movie.trackName ||
  movie.collectionName ||
  "Movie";

 const image = movie.artworkUrl100
  ? movie.artworkUrl100.replace("100x100","400x400")
  : "";

 const description = movie.longDescription ||
  movie.shortDescription ||
  movie.primaryGenreName ||
  "Movie information";

 const link = movie.trackViewUrl || "";

 const preview = movie.previewUrl || "";

 return `
 <div class="card media-card">

  <img src="${escapeHTML(image)}"
   alt="${escapeHTML(title)}"
   onerror="this.style.display='none'">

  <h3>${escapeHTML(title)}</h3>

  <p>${escapeHTML(description.slice(0,110))}</p>

  ${preview ? `
   <audio controls preload="none"
    src="${escapeHTML(preview)}"></audio>
  ` : ""}

  ${link ? `
   <a href="${escapeHTML(link)}"
    target="_blank" rel="noopener noreferrer">
    <button class="green">View Movie</button>
   </a>
  ` : ""}

 </div>
 `;

}


async function getMovieResults(term){

 const url =
  "https://itunes.apple.com/search?term="+
  encodeURIComponent(term)+
  "&media=movie&entity=movie&country=ng&limit=20";

 const response = await fetch(url);

 if(!response.ok){

  throw new Error("Movie service unavailable.");

 }

 const data = await response.json();

 return data.results || [];

}


window.searchMovies = async function(){

 const term = document.getElementById("movieSearch").value.trim();

 if(!term){

  return message("Enter a movie title.");

 }

 const box = document.getElementById("movieResults");

 box.innerHTML = '<div class="empty">Searching movies...</div>';

 try{

  const results = await getMovieResults(term);

  if(!results.length){

   box.innerHTML =
    '<div class="empty">No movies found. Try another title.</div>';

   return;

  }

  box.innerHTML = results.map(movieCard).join("");

 }catch(error){

  box.innerHTML =
   '<div class="empty">Could not load movies. Please try again.</div>';

  console.error(error);

 }

};


window.loadMovies = async function(){

 const box = document.getElementById("movieResults");

 box.innerHTML =
  '<div class="empty">Discovering movies...</div>';

 try{

  const terms = [
   "action movies",
   "comedy movies",
   "Nollywood movies"
  ];

  const lists = await Promise.all(
   terms.map(term=>getMovieResults(term))
  );

  const all = lists.flat();

  const unique = [...new Map(
   all.map(item=>[item.trackId,item])
  ).values()];

  box.innerHTML = unique.length
   ? unique.map(movieCard).join("")
   : '<div class="empty">No movies found.</div>';

 }catch(error){

  box.innerHTML =
   '<div class="empty">Movie service is temporarily unavailable.</div>';

  console.error(error);

 }

};


/* MUSIC DISCOVERY */

function musicCard(song){

 const title = song.trackName || "Unknown song";

 const artist = song.artistName || "Unknown artist";

 const image = song.artworkUrl100
  ? song.artworkUrl100.replace("100x100","400x400")
  : "";

 const preview = song.previewUrl || "";

 const link = song.trackViewUrl || "";

 return `
 <div class="card media-card">

  <img src="${escapeHTML(image)}"
   alt="${escapeHTML(title)}"
   onerror="this.style.display='none'">

  <h3>${escapeHTML(title)}</h3>

  <p>${escapeHTML(artist)}</p>

  ${preview ? `
   <audio controls preload="none"
    src="${escapeHTML(preview)}"></audio>
  ` : "<p>No preview available</p>"}

  ${link ? `
   <a href="${escapeHTML(link)}"
    target="_blank" rel="noopener noreferrer">
    <button class="green">Open Apple Music</button>
   </a>
  ` : ""}

 </div>
 `;

}


async function getMusicResults(term){

 const url =
  "https://itunes.apple.com/search?term="+
  encodeURIComponent(term)+
  "&media=music&entity=song&country=ng&limit=20";

 const response = await fetch(url);

 if(!response.ok){

  throw new Error("Music service unavailable.");

 }

 const data = await response.json();

 return data.results || [];

}


window.searchMusic = async function(){

 const term = document.getElementById("musicSearch").value.trim();

 if(!term){

  return message("Enter a song or artist name.");

 }

 const box = document.getElementById("musicResults");

 box.innerHTML = '<div class="empty">Searching music...</div>';

 try{

  const results = await getMusicResults(term);

  box.innerHTML = results.length
   ? results.map(musicCard).join("")
   : '<div class="empty">No music found.</div>';

 }catch(error){

  box.innerHTML =
   '<div class="empty">Could not load music. Try again.</div>';

  console.error(error);

 }

};


window.loadMusic = async function(){

 const box = document.getElementById("musicResults");

 box.innerHTML =
  '<div class="empty">Discovering music...</div>';

 try{

  const terms = [
   "Afrobeats",
   "Nigerian music",
   "Gospel music"
  ];

  const lists = await Promise.all(
   terms.map(term=>getMusicResults(term))
  );

  const all = lists.flat();

  const unique = [...new Map(
   all.map(item=>[item.trackId,item])
  ).values()];

  box.innerHTML = unique.length
   ? unique.map(musicCard).join("")
   : '<div class="empty">No music found.</div>';

 }catch(error){

  box.innerHTML =
   '<div class="empty">Music service is temporarily unavailable.</div>';

  console.error(error);

 }

};


/* COMMUNITY POSTS */

window.createPost = async function(){

 if(!requireLogin()) return;

 const text = document.getElementById("postText").value.trim();

 const file = document.getElementById("postFile").files[0];

 if(!text && !file){

  return message("Write something or attach a file.");

 }

 try{

  let mediaURL = "";

  let mediaType = "";

  if(file){

   mediaURL = await uploadFile(
    file,
    "posts/"+currentUser.uid+"/"+Date.now()+"_"+file.name
   );

   mediaType = file.type.startsWith("video/")
    ? "video"
    : "image";

  }

  await addDoc(collection(db,"posts"),{

   uid:currentUser.uid,

   email:currentUser.email,

   text:text,

   mediaURL:mediaURL,

   mediaType:mediaType,

   status:"published",

   createdAt:serverTimestamp()

  });

  document.getElementById("postText").value = "";

  document.getElementById("postFile").value = "";

  message("Post published successfully!");

  loadPosts();

 }catch(error){

  message(error.message);

 }

};


window.loadPosts = async function(){

 const box = document.getElementById("postsList");

 box.innerHTML =
  '<div class="empty">Loading posts...</div>';

 try{

  const snapshot = await getDocs(
   query(
    collection(db,"posts"),
    orderBy("createdAt","desc")
   )
  );

  if(snapshot.empty){

   box.innerHTML =
    '<div class="empty">No posts yet. Be the first to post!</div>';

   return;

  }

  box.innerHTML = snapshot.docs.map(docSnap=>{

   const post = docSnap.data();

   let media = "";

   if(post.mediaURL && post.mediaType==="image"){

    media =
     `<img src="${escapeHTML(post.mediaURL)}" alt="Post image">`;

   }

   if(post.mediaURL && post.mediaType==="video"){

    media =
     `<video controls src="${escapeHTML(post.mediaURL)}"></video>`;

   }

   return `
    <div class="post">

     <p>${escapeHTML(post.email || "StoryVerse user")}</p>

     <p>${escapeHTML(post.text || "")}</p>

     ${media}

    </div>
   `;

  }).join("");

 }catch(error){

  box.innerHTML =
   '<div class="empty">Unable to load posts.</div>';

  console.error(error);

 }

};


/* CONTENT SUBMISSION */

window.submitContent = async function(){

 if(!requireLogin()) return;

 const type = document.getElementById("contentType").value;

 const title = document.getElementById("contentTitle").value.trim();

 const artist = document.getElementById("contentArtist").value.trim();

 const description =
  document.getElementById("contentDescription").value.trim();

 const file = document.getElementById("contentFile").files[0];

 const cover = document.getElementById("contentCover").files[0];

 const confirmed =
  document.getElementById("rightsConfirm").checked;

 if(!title || !file){

  return message("Enter a title and choose a content file.");

 }

 if(!confirmed){

  return message(
   "Please confirm that you own or have permission to distribute this content."
  );

 }

 try{

  message("Uploading your submission. Please wait...");

  const fileURL = await uploadFile(
   file,
   "submissions/"+currentUser.uid+"/"+Date.now()+"_"+file.name
  );

  let coverURL = "";

  if(cover){

   coverURL = await uploadFile(
    cover,
    "submission-covers/"+currentUser.uid+"/"+Date.now()+"_"+cover.name
   );

  }

  await addDoc(collection(db,"submissions"),{

   uid:currentUser.uid,

   email:currentUser.email,

   type:type,

   title:title,

   artist:artist,

   description:description,

   fileURL:fileURL,

   coverURL:coverURL,

   originalFileName:file.name,

   status:"pending",

   createdAt:serverTimestamp()

  });

  document.getElementById("contentTitle").value = "";

  document.getElementById("contentArtist").value = "";

  document.getElementById("contentDescription").value = "";

  document.getElementById("contentFile").value = "";

  document.getElementById("contentCover").value = "";

  document.getElementById("rightsConfirm").checked = false;

  message("Your content has been submitted for admin approval.");

 }catch(error){

  message(error.message);

 }

};


/* ADVERTISEMENT SUBMISSION */

window.submitAd = async function(){

 if(!requireLogin()) return;

 const name = document.getElementById("adName").value.trim();

 const description =
  document.getElementById("adDescription").value.trim();

 const link = document.getElementById("adLink").value.trim();

 const select = document.getElementById("adPackage");

 const packageName = select.value;

 const amount = Number(
  select.selectedOptions[0].dataset.amount
 );

 if(!name || !description){

  return message(
   "Enter your advertisement name and description."
  );

 }

 if(link && !/^https?:\/\//i.test(link)){

  return message(
   "Enter a valid link beginning with https:// or http://"
  );

 }

 try{

  const result = await addDoc(
   collection(db,"advertisements"),
   {

    uid:currentUser.uid,

    email:currentUser.email,

    name:name,

    description:description,

    link:link,

    package:packageName,

    amount:amount,

    status:"awaiting_payment",

    createdAt:serverTimestamp()

   }
  );

  pendingAdId = result.id;

  document.getElementById("paymentService").value =
   "Advertisement";

  document.getElementById("paymentAmount").value = amount;

  showSection("payment");

  message(
   "Advertisement submitted. Please pay and upload your payment proof."
  );

 }catch(error){

  message(error.message);

 }

};


/* PAYMENT */

window.copyAccount = async function(){

 try{

  await navigator.clipboard.writeText("6587578800");

  message("OPay account number copied.");

 }catch(error){

  message("OPay account number: 6587578800");

 }

};


window.submitPayment = async function(){

 if(!requireLogin()) return;

 const service =
  document.getElementById("paymentService").value;

 const amount =
  Number(document.getElementById("paymentAmount").value);

 const reference =
  document.getElementById("paymentReference").value.trim();

 const file =
  document.getElementById("paymentFile").files[0];

 if(!amount || amount<=0 || !file){

  return message(
   "Enter the amount and upload your payment screenshot."
  );

 }

 if(!file.type.startsWith("image/")){

  return message("Please upload an image of your payment proof.");

 }

 try{

  message("Uploading payment proof...");

  const proofURL = await uploadFile(
   file,
   "payment-proofs/"+currentUser.uid+"/"+Date.now()+"_"+file.name
  );

  await addDoc(collection(db,"payments"),{

   uid:currentUser.uid,

   email:currentUser.email,

   service:service,

   amount:amount,

   reference:reference,

   proofURL:proofURL,

   advertisementId:
    service==="Advertisement" ? pendingAdId : null,

   status:"pending",

   createdAt:serverTimestamp()

  });

  document.getElementById("paymentAmount").value = "";

  document.getElementById("paymentReference").value = "";

  document.getElementById("paymentFile").value = "";

  pendingAdId = null;

  message(
   "Payment proof submitted. Admin will verify your payment."
  );

  loadPaymentHistory();

 }catch(error){

  message(error.message);

 }

};


window.loadPaymentHistory = async function(){

 const box = document.getElementById("paymentHistory");

 if(!currentUser){

  box.innerHTML =
   '<p class="empty">Login to view your payment records.</p>';

  return;

 }

 box.innerHTML =
  '<p>Loading payment records...</p>';

 try{

  const snapshot = await getDocs(
   query(
    collection(db,"payments"),
    where("uid","==",currentUser.uid)
   )
  );

  if(snapshot.empty){

   box.innerHTML =
    '<p class="empty">No payment records yet.</p>';

   return;

  }

  const records = snapshot.docs.map(d=>d.data());

  records.sort((a,b)=>{

   const dateA = a.createdAt?.seconds || 0;

   const dateB = b.createdAt?.seconds || 0;

   return dateB-dateA;

  });

  box.innerHTML = records.map(item=>`

   <div class="card" style="margin:10px 0">

    <h3>${escapeHTML(item.service)}</h3>

    <p>Amount: ₦${Number(item.amount).toLocaleString()}</p>

    <p>Reference: ${escapeHTML(item.reference || "Not supplied")}</p>

    <span class="status">
     ${escapeHTML(item.status || "pending")}
    </span>

   </div>

  `).join("");

 }catch(error){

  box.innerHTML =
   '<p>Unable to load payment records.</p>';

  console.error(error);

 }

};


/* HOME CONTENT */

async function loadHome(){

 try{

  const movies = await getMovieResults("popular movies");

  document.getElementById("homeMovies").innerHTML =
   movies.slice(0,6).map(movieCard).join("");

 }catch(error){

  document.getElementById("homeMovies").innerHTML =
   '<div class="empty">Movies temporarily unavailable.</div>';

 }

 try{

  const music = await getMusicResults("Afrobeats");

  document.getElementById("homeMusic").innerHTML =
   music.slice(0,6).map(musicCard).join("");

 }catch(error){

  document.getElementById("homeMusic").innerHTML =
   '<div class="empty">Music temporarily unavailable.</div>';

 }

}


/* START WEBSITE */

loadHome();

loadMovies();

loadMusic();

</script>

</body>
</html>
