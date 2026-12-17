<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<meta name="theme-color" content="#071b16">
<title>StoryVerse Easy Download</title>

<style>
:root{
 --bg:#071b16;
 --card:#102820;
 --card2:#15372c;
 --green:#20d47b;
 --green2:#0ba95c;
 --white:#ffffff;
 --muted:#a8bdb3;
 --border:#244638;
 --red:#ff6262;
 --yellow:#ffd166;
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
 min-height:100vh;
 padding-bottom:85px;
}

header{
 background:#0b2119;
 padding:15px;
 display:flex;
 align-items:center;
 justify-content:space-between;
 position:sticky;
 top:0;
 z-index:50;
 border-bottom:1px solid var(--border);
}

.logo{
 font-size:19px;
 font-weight:bold;
 color:var(--green);
}

.header-btn{
 border:0;
 background:var(--green);
 color:#062016;
 padding:10px 14px;
 border-radius:9px;
 font-weight:bold;
}

.container{
 max-width:900px;
 margin:auto;
 padding:15px;
}

h2{
 font-size:21px;
 margin:12px 0;
}

h3{
 margin-bottom:8px;
}

p{
 color:var(--muted);
 line-height:1.5;
}

.card{
 background:var(--card);
 border:1px solid var(--border);
 border-radius:14px;
 padding:15px;
 margin-bottom:15px;
}

input,textarea,select{
 width:100%;
 padding:13px;
 margin:8px 0;
 border-radius:9px;
 border:1px solid var(--border);
 background:#091d16;
 color:white;
 outline:none;
 font-size:15px;
}

textarea{
 min-height:90px;
 resize:vertical;
}

button{
 cursor:pointer;
}

.btn{
 background:var(--green);
 color:#062016;
 border:0;
 border-radius:9px;
 padding:12px 15px;
 font-weight:bold;
 width:100%;
 margin-top:8px;
}

.btn-secondary{
 background:#1d4937;
 color:white;
}

.btn-danger{
 background:#a83232;
 color:white;
}

.small{
 font-size:12px;
}

.muted{
 color:var(--muted);
}

.hidden{
 display:none!important;
}

.tabs{
 display:flex;
 gap:8px;
 overflow-x:auto;
 padding:5px 0 12px;
}

.tab{
 background:#15372c;
 border:1px solid var(--border);
 padding:10px 15px;
 border-radius:20px;
 white-space:nowrap;
 color:white;
}

.tab.active{
 background:var(--green);
 color:#062016;
 font-weight:bold;
}

.page{
 display:none;
}

.page.active{
 display:block;
}

.bottom-nav{
 position:fixed;
 bottom:0;
 left:0;
 right:0;
 background:#0b2119;
 border-top:1px solid var(--border);
 display:flex;
 justify-content:space-around;
 padding:9px 2px;
 z-index:100;
}

.nav-item{
 border:0;
 background:transparent;
 color:var(--muted);
 font-size:11px;
 display:flex;
 flex-direction:column;
 align-items:center;
 gap:4px;
 min-width:0;
}

.nav-item span{
 font-size:20px;
}

.nav-item.active{
 color:var(--green);
 font-weight:bold;
}

.grid{
 display:grid;
 grid-template-columns:repeat(2,minmax(0,1fr));
 gap:12px;
}

.media-card{
 background:var(--card);
 border:1px solid var(--border);
 border-radius:12px;
 padding:10px;
 min-width:0;
 overflow:hidden;
}

.media-card img{
 width:100%;
 height:180px;
 object-fit:cover;
 border-radius:9px;
 background:#000;
}

.media-card h3{
 font-size:14px;
 margin:9px 0 5px;
}

.media-card p{
 font-size:12px;
}

.media-card a{
 display:block;
 text-align:center;
 background:var(--green);
 color:#062016;
 text-decoration:none;
 border-radius:8px;
 padding:10px;
 margin-top:10px;
 font-weight:bold;
 font-size:13px;
}

.post-media{
 width:100%;
 max-height:450px;
 object-fit:contain;
 background:#000;
 border-radius:10px;
 margin-top:10px;
}

.post{
 background:var(--card);
 border:1px solid var(--border);
 border-radius:13px;
 padding:13px;
 margin-bottom:12px;
}

.post video{
 width:100%;
 max-height:450px;
 background:#000;
 border-radius:10px;
 margin-top:10px;
}

.badge{
 display:inline-block;
 padding:5px 9px;
 border-radius:20px;
 font-size:11px;
 background:#1b4934;
 color:var(--green);
}

.price{
 font-size:22px;
 color:var(--green);
 font-weight:bold;
 margin:10px 0;
}

.notice{
 background:#173a2c;
 border:1px solid #286247;
 border-radius:10px;
 padding:12px;
 margin:10px 0;
 font-size:13px;
}

.status{
 color:var(--yellow);
 font-size:12px;
}

footer{
 text-align:center;
 color:var(--muted);
 padding:20px;
 font-size:12px;
}

@media(max-width:400px){
 .media-card img{height:145px}
 .logo{font-size:16px}
 .grid{gap:8px}
 .container{padding:10px}
}
</style>
</head>

<body>

<header>
 <div class="logo">🎬 StoryVerse</div>
 <button class="header-btn" id="headerAccount"
 onclick="showPage('account')">My Account</button>
</header>

<div class="container">

<!-- HOME -->
<section class="page active" id="home">

 <div class="card">
  <h2>Welcome to StoryVerse</h2>
  <p>Discover movies, enjoy music, share content and promote your work.</p>
  <button class="btn" id="homeLoginBtn"
  onclick="showPage('account')">Login / Create Account</button>
 </div>

 <h2>Explore StoryVerse</h2>

 <div class="grid">
  <div class="card">
   <h3>🎬 Movies</h3>
   <p>Search for movies.</p>
   <button class="btn" onclick="showPage('movies')">Explore Movies</button>
  </div>

  <div class="card">
   <h3>🎵 Music</h3>
   <p>Discover songs and previews.</p>
   <button class="btn" onclick="showPage('music')">Explore Music</button>
  </div>

  <div class="card">
   <h3>👥 Community</h3>
   <p>Share posts with others.</p>
   <button class="btn" onclick="showPage('community')">Open Community</button>
  </div>

  <div class="card">
   <h3>📢 Advertise</h3>
   <p>Promote your content.</p>
   <button class="btn" onclick="showPage('advert')">Promote Now</button>
  </div>
 </div>
</section>

<!-- MOVIES -->
<section class="page" id="movies">
 <h2>🎬 Discover Movies</h2>
 <p>Search movie listings from the Apple catalogue.</p>

 <input id="movieSearch" placeholder="Search movie title...">

 <button class="btn" onclick="searchMovies()">Search Movies</button>

 <div class="tabs">
  <button class="tab" onclick="movieQuick('action')">Action</button>
  <button class="tab" onclick="movieQuick('comedy')">Comedy</button>
  <button class="tab" onclick="movieQuick('nollywood')">Nollywood</button>
  <button class="tab" onclick="movieQuick('drama')">Drama</button>
  <button class="tab" onclick="movieQuick('adventure')">Adventure</button>
 </div>

 <div id="movieResults" class="grid">
  <p>Loading movies...</p>
 </div>
</section>

<!-- MUSIC -->
<section class="page" id="music">
 <h2>🎵 Discover Music</h2>

 <input id="musicSearch" placeholder="Search song or artist...">

 <button class="btn" onclick="searchMusic()">Search Music</button>

 <div class="tabs">
  <button class="tab" onclick="musicQuick('Afrobeats')">Afrobeats</button>
  <button class="tab" onclick="musicQuick('Nigerian music')">Nigerian</button>
  <button class="tab" onclick="musicQuick('Gospel')">Gospel</button>
  <button class="tab" onclick="musicQuick('Hip Hop')">Hip Hop</button>
 </div>

 <div id="musicResults" class="grid">
  <p>Loading music...</p>
 </div>
</section>

<!-- COMMUNITY -->
<section class="page" id="community">
 <h2>👥 Community</h2>

 <div class="card">
  <h3>Create a Post</h3>

  <textarea id="postText"
  placeholder="What's on your mind?"></textarea>

  <label class="small">Add photo or video (optional)</label>
  <input type="file" id="postFile"
  accept="image/*,video/*">

  <button class="btn" onclick="createPost()">Publish Post</button>
 </div>

 <h3>Latest Community Posts</h3>
 <div id="postsList">
  <p>Loading posts...</p>
 </div>
</section>

<!-- SUBMIT CONTENT -->
<section class="page" id="submit">
 <h2>📤 Submit Your Content</h2>

 <div class="notice">
  Only submit movies, music and other content that you own or have permission to distribute.
 </div>

 <div class="card">
  <label>Content Type</label>
  <select id="submissionType">
   <option value="Movie">Movie</option>
   <option value="Music">Music</option>
  </select>

  <label>Title</label>
  <input id="submissionTitle" placeholder="Content title">

  <label>Owner / Artist</label>
  <input id="submissionOwner" placeholder="Owner or artist name">

  <label>Description</label>
  <textarea id="submissionDescription"
  placeholder="Describe your content"></textarea>

  <label>Upload audio or video</label>
  <input type="file" id="submissionFile"
  accept="audio/*,video/*">

  <label>Cover image (optional)</label>
  <input type="file" id="submissionCover"
  accept="image/*">

  <label class="small">
   <input type="checkbox" id="ownershipConfirm"
   style="width:auto">
   I own this content or have permission to submit it.
  </label>

  <button class="btn" onclick="submitContent()">Submit Content</button>
 </div>
</section>

<!-- ADVERT -->
<section class="page" id="advert">
 <h2>📢 Promote Your Content</h2>

 <p>Select an advertising package.</p>

 <div class="card">
  <h3>1 Day</h3>
  <div class="price">₦1,000</div>
  <button class="btn" onclick="selectAdvert('1 Day',1000)">Select Package</button>
 </div>

 <div class="card">
  <h3>3 Days</h3>
  <div class="price">₦2,000</div>
  <button class="btn" onclick="selectAdvert('3 Days',2000)">Select Package</button>
 </div>

 <div class="card">
  <h3>7 Days</h3>
  <div class="price">₦5,000</div>
  <button class="btn" onclick="selectAdvert('7 Days',5000)">Select Package</button>
 </div>

 <div class="card">
  <h3>14 Days</h3>
  <div class="price">₦8,000</div>
  <button class="btn" onclick="selectAdvert('14 Days',8000)">Select Package</button>
 </div>

 <div class="card">
  <h3>30 Days</h3>
  <div class="price">₦15,000</div>
  <button class="btn" onclick="selectAdvert('30 Days',15000)">Select Package</button>
 </div>
</section>

<!-- PAYMENT -->
<section class="page" id="payment">
 <h2>💳 Make Payment</h2>

 <div class="card">
  <h3>OPay Payment Details</h3>
  <p>Bank: OPay</p>
  <h2 id="opayNumber">6587578800</h2>

  <button class="btn" onclick="copyAccount()">Copy Account Number</button>

  <div class="notice">
   Before transferring, confirm that the beneficiary name displayed by OPay is correct.
  </div>
 </div>

 <div class="card">
  <h3>Payment Information</h3>

  <label>Service</label>
  <select id="paymentService">
   <option>Advertisement</option>
   <option>Sponsored Post</option>
   <option>Featured Music</option>
   <option>Featured Movie</option>
   <option>Premium Membership</option>
  </select>

  <label>Amount (₦)</label>
  <input type="number" id="paymentAmount"
  placeholder="Enter amount">

  <label>Transaction Reference</label>
  <input id="transactionReference"
  placeholder="Enter transaction reference">

  <label>Upload payment screenshot</label>
  <input type="file" id="paymentScreenshot"
  accept="image/*">

  <button class="btn" onclick="submitPayment()">Submit Payment Proof</button>
 </div>
</section>

<!-- ACCOUNT -->
<section class="page" id="account">
 <h2>👤 My Account</h2>

 <div class="card" id="authBox">
  <div class="tabs">
   <button class="tab active" onclick="authMode('login',this)">Login</button>
   <button class="tab" onclick="authMode('register',this)">Create Account</button>
  </div>

  <input id="authName" placeholder="Full name" class="hidden">
  <input id="authEmail" type="email" placeholder="Email address">
  <input id="authPassword" type="password" placeholder="Password">

  <button class="btn" id="authSubmit"
  onclick="authenticate()">Login</button>

  <p id="authMessage" class="small"></p>
 </div>

 <div class="card hidden" id="profileBox">
  <h3>My Profile</h3>
  <p id="profileName"></p>
  <p id="profileEmail"></p>

  <button class="btn btn-secondary"
  onclick="showPage('payment')">Make Payment</button>

  <button class="btn btn-secondary"
  onclick="loadPaymentHistory()">Payment History</button>

  <button class="btn btn-danger"
  onclick="logout()">Logout</button>
 </div>

 <div class="card">
  <h3>My Payment History</h3>
  <div id="paymentHistory">
   <p>Login to view your payment history.</p>
  </div>
 </div>
</section>

</div>

<footer>
 StoryVerse Easy Download<br>
 Discover • Share • Promote
</footer>

<nav class="bottom-nav">
 <button class="nav-item active" onclick="showPage('home',this)">
  <span>🏠</span>Home
 </button>

 <button class="nav-item" onclick="showPage('movies',this)">
  <span>🎬</span>Movies
 </button>

 <button class="nav-item" onclick="showPage('music',this)">
  <span>🎵</span>Music
 </button>

 <button class="nav-item" onclick="showPage('community',this)">
  <span>👥</span>Community
 </button>

 <button class="nav-item" onclick="showPage('account',this)">
  <span>👤</span>Account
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
 doc,
 setDoc,
 getDoc,
 addDoc,
 collection,
 query,
 orderBy,
 limit,
 getDocs,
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


/* FIREBASE CONFIGURATION */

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
let selectedAdvertPackage = "";
let selectedAdvertAmount = 0;
let currentAuthMode = "login";


/* SAFE HTML */

function escapeHTML(value){
 return String(value ?? "").replace(/[&<>"']/g,char=>({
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
  return ["https:","http:"].includes(url.protocol) ? url.href : "";
 }catch{
  return "";
 }
}

function showMessage(id,message){
 const element=document.getElementById(id);
 if(element) element.textContent=message;
}


/* NAVIGATION */

window.showPage=function(page,button){
 document.querySelectorAll(".page").forEach(p=>{
  p.classList.remove("active");
 });

 const target=document.getElementById(page);
 if(target) target.classList.add("active");

 document.querySelectorAll(".nav-item").forEach(n=>{
  n.classList.remove("active");
 });

 if(button && button.classList.contains("nav-item")){
  button.classList.add("active");
 }else{
  const nav=[...document.querySelectorAll(".nav-item")];
  const matching=nav.find(n=>n.getAttribute("onclick")?.includes(`'${page}'`));
  if(matching) matching.classList.add("active");
 }

 if(page==="community") loadPosts();
 if(page==="movies") searchMovies();
 if(page==="music") searchMusic();
 if(page==="account" && currentUser) loadPaymentHistory();

 window.scrollTo({top:0,behavior:"smooth"});
};


/* AUTH MODE */

window.authMode=function(mode,button){
 currentAuthMode=mode;

 document.getElementById("authName")
 .classList.toggle("hidden",mode!=="register");

 document.getElementById("authSubmit").textContent=
 mode==="register"?"Create Account":"Login";

 document.querySelectorAll("#authBox .tab").forEach(t=>{
  t.classList.remove("active");
 });

 if(button) button.classList.add("active");
};


/* REGISTER AND LOGIN */

window.authenticate=async function(){
 const email=document.getElementById("authEmail").value.trim();
 const password=document.getElementById("authPassword").value;
 const name=document.getElementById("authName").value.trim();

 if(!email || !password){
  showMessage("authMessage","Enter your email and password.");
  return;
 }

 if(password.length<6){
  showMessage("authMessage","Password must contain at least 6 characters.");
  return;
 }

 const btn=document.getElementById("authSubmit");
 btn.disabled=true;

 try{
  if(currentAuthMode==="register"){
   if(!name){
    showMessage("authMessage","Enter your full name.");
    btn.disabled=false;
    return;
   }

   const result=await createUserWithEmailAndPassword(auth,email,password);

   await setDoc(doc(db,"users",result.user.uid),{
    uid:result.user.uid,
    name:name,
    email:email,
    createdAt:serverTimestamp(),
    balance:0
   });

   showMessage("authMessage","Account created successfully.");

  }else{
   await signInWithEmailAndPassword(auth,email,password);
   showMessage("authMessage","Login successful.");
  }

 }catch(error){
  showMessage("authMessage",error.code+" : "+error.message);
 }finally{
  btn.disabled=false;
 }
};


/* AUTH STATE */

onAuthStateChanged(auth,async user=>{
 currentUser=user;

 const authBox=document.getElementById("authBox");
 const profileBox=document.getElementById("profileBox");
 const loginBtn=document.getElementById("homeLoginBtn");

 if(user){
  authBox.classList.add("hidden");
  profileBox.classList.remove("hidden");
  loginBtn.classList.add("hidden");

  document.getElementById("headerAccount").textContent="My Account";

  let name=user.email;

  try{
   const snap=await getDoc(doc(db,"users",user.uid));
   if(snap.exists()){
    name=snap.data().name || user.email;
   }
  }catch(error){
   console.error(error);
  }

  document.getElementById("profileName").textContent="Name: "+name;
  document.getElementById("profileEmail").textContent="Email: "+user.email;

  loadPaymentHistory();

 }else{
  authBox.classList.remove("hidden");
  profileBox.classList.add("hidden");
  loginBtn.classList.remove("hidden");

  document.getElementById("headerAccount").textContent="Login";
  document.getElementById("paymentHistory").innerHTML=
  "<p>Login to view your payment history.</p>";
 }
});


window.logout=async function(){
 try{
  await signOut(auth);
  alert("You have logged out.");
  showPage("home");
 }catch(error){
  alert(error.message);
 }
};


/* MOVIE SEARCH - NIGERIA THEN US FALLBACK */

async function getMovieResults(term,country){
 const url=
 `https://itunes.apple.com/search?term=${encodeURIComponent(term)}&media=movie&entity=movie&limit=30&country=${country}`;

 const response=await fetch(url);

 if(!response.ok) throw new Error("Movie catalogue request failed.");

 return await response.json();
}

window.searchMovies=async function(term){
 const input=document.getElementById("movieSearch");
 const container=document.getElementById("movieResults");

 term=term || input.value.trim();

 if(!term) term="popular movies";

 container.innerHTML="<p>Searching for movies...</p>";

 try{
  let data=await getMovieResults(term,"ng");

  if(!data.results || data.results.length===0){
   data=await getMovieResults(term,"us");
  }

  if(!data.results || data.results.length===0){
   container.innerHTML=
   "<p>No movies found. Try another title or search term.</p>";
   return;
  }

  container.innerHTML=data.results.map(movie=>{
   const image=safeURL(movie.artworkUrl100);
   const link=safeURL(movie.trackViewUrl);

   return `
    <div class="media-card">
     ${image?`<img src="${escapeHTML(image)}" alt="Movie poster" loading="lazy">`:""}
     <h3>${escapeHTML(movie.trackName || "Untitled Movie")}</h3>
     <p>${escapeHTML(movie.longDescription || movie.shortDescription || "Movie listing.")}</p>
     ${link?`<a href="${escapeHTML(link)}" target="_blank" rel="noopener noreferrer">View Movie</a>`:""}
    </div>
   `;
  }).join("");

 }catch(error){
  console.error(error);
  container.innerHTML=
  "<p>Unable to load movies. Check your internet connection and try again.</p>";
 }
};

window.movieQuick=function(term){
 document.getElementById("movieSearch").value=term;
 searchMovies(term);
};


/* MUSIC SEARCH */

window.searchMusic=async function(term){
 const input=document.getElementById("musicSearch");
 const container=document.getElementById("musicResults");

 term=term || input.value.trim();

 if(!term) term="Afrobeats Nigeria";

 container.innerHTML="<p>Searching for music...</p>";

 try{
  const url=
  `https://itunes.apple.com/search?term=${encodeURIComponent(term)}&media=music&entity=song&limit=30&country=ng`;

  const response=await fetch(url);
  if(!response.ok) throw new Error("Music search failed.");

  const data=await response.json();

  if(!data.results || data.results.length===0){
   container.innerHTML="<p>No music found. Try another artist or song.</p>";
   return;
  }

  container.innerHTML=data.results.map((song,index)=>{
   const image=safeURL(song.artworkUrl100);
   const preview=safeURL(song.previewUrl);
   const link=safeURL(song.trackViewUrl);

   return `
    <div class="media-card">
     ${image?`<img src="${escapeHTML(image)}" alt="Music artwork" loading="lazy">`:""}
     <h3>${escapeHTML(song.trackName || "Unknown Song")}</h3>
     <p>${escapeHTML(song.artistName || "Unknown Artist")}</p>
     ${preview?`
      <audio controls preload="none" style="width:100%;margin-top:10px">
       <source src="${escapeHTML(preview)}">
      </audio>`:"<p>No preview available.</p>"}
     ${link?`<a href="${escapeHTML(link)}" target="_blank" rel="noopener noreferrer">View Music</a>`:""}
    </div>
   `;
  }).join("");

 }catch(error){
  console.error(error);
  container.innerHTML="<p>Unable to load music. Try again.</p>";
 }
};

window.musicQuick=function(term){
 document.getElementById("musicSearch").value=term;
 searchMusic(term);
};


/* COMMUNITY POSTS */

let videoObserver=null;

function setupVideoObserver(){
 if(videoObserver) videoObserver.disconnect();

 if(!("IntersectionObserver" in window)) return;

 videoObserver=new IntersectionObserver(entries=>{
  entries.forEach(entry=>{
   const video=entry.target;

   if(entry.isIntersecting){
    video.play().catch(()=>{});
   }else{
    video.pause();
   }
  });
 },{threshold:0.6});

 document.querySelectorAll(".auto-video").forEach(video=>{
  videoObserver.observe(video);
 });
}


window.createPost=async function(){
 if(!currentUser){
  alert("Please login before publishing a post.");
  showPage("account");
  return;
 }

 const textValue=document.getElementById("postText").value.trim();
 const file=document.getElementById("postFile").files[0];

 if(!textValue && !file){
  alert("Write something or select a photo/video.");
  return;
 }

 if(file && file.size>100*1024*1024){
  alert("Maximum upload size is 100MB.");
  return;
 }

 if(file && !(file.type.startsWith("image/") || file.type.startsWith("video/"))){
  alert("Only images and videos are allowed.");
  return;
 }

 try{
  let mediaURL="";
  let mediaType="";

  if(file){
   const fileRef=ref(storage,
   `posts/${currentUser.uid}/${Date.now()}_${file.name}`);

   await uploadBytes(fileRef,file);
   mediaURL=await getDownloadURL(fileRef);
   mediaType=file.type.startsWith("video/")?"video":"image";
  }

  const snap=await getDoc(doc(db,"users",currentUser.uid));
  const userData=snap.exists()?snap.data():{};

  await addDoc(collection(db,"posts"),{
   uid:currentUser.uid,
   name:userData.name || currentUser.email,
   text:textValue,
   mediaURL:mediaURL,
   mediaType:mediaType,
   status:"published",
   createdAt:serverTimestamp()
  });

  document.getElementById("postText").value="";
  document.getElementById("postFile").value="";

  alert("Post published successfully.");
  loadPosts();

 }catch(error){
  alert("Post failed: "+error.code+" "+error.message);
 }
};


window.loadPosts=async function(){
 const container=document.getElementById("postsList");

 container.innerHTML="<p>Loading community posts...</p>";

 try{
  const q=query(
   collection(db,"posts"),
   orderBy("createdAt","desc"),
   limit(50)
  );

  const snapshot=await getDocs(q);

  if(snapshot.empty){
   container.innerHTML="<p>No community posts yet.</p>";
   return;
  }

  container.innerHTML=snapshot.docs.map(item=>{
   const post=item.data();

   let media="";

   const url=safeURL(post.mediaURL);

   if(url && post.mediaType==="video"){
    media=`
     <video class="post-media auto-video"
      src="${escapeHTML(url)}"
      autoplay muted loop playsinline controls
      preload="metadata"></video>`;
   }else if(url && post.mediaType==="image"){
    media=`
     <img class="post-media"
      src="${escapeHTML(url)}"
      alt="Community post image"
      loading="lazy">`;
   }

   return `
    <div class="post">
     <strong>${escapeHTML(post.name || "StoryVerse User")}</strong>
     <p>${escapeHTML(post.text || "")}</p>
     ${media}
    </div>
   `;
  }).join("");

  setupVideoObserver();

 }catch(error){
  console.error(error);
  container.innerHTML="<p>Could not load posts: "+escapeHTML(error.message)+"</p>";
 }
};


/* CONTENT SUBMISSION */

window.submitContent=async function(){
 if(!currentUser){
  alert("Login first.");
  showPage("account");
  return;
 }

 const type=document.getElementById("submissionType").value;
 const title=document.getElementById("submissionTitle").value.trim();
 const owner=document.getElementById("submissionOwner").value.trim();
 const description=document.getElementById("submissionDescription").value.trim();

 const file=document.getElementById("submissionFile").files[0];
 const cover=document.getElementById("submissionCover").files[0];

 const confirmed=document.getElementById("ownershipConfirm").checked;

 if(!title || !owner || !file){
  alert("Enter the title, owner and select your content file.");
  return;
 }

 if(!confirmed){
  alert("Confirm that you own the content or have permission.");
  return;
 }

 if(file.size>100*1024*1024){
  alert("Content file must not exceed 100MB.");
  return;
 }

 if(type==="Movie" && !file.type.startsWith("video/")){
  alert("Select a video file for a movie submission.");
  return;
 }

 if(type==="Music" && !file.type.startsWith("audio/")){
  alert("Select an audio file for a music submission.");
  return;
 }

 if(cover && (!cover.type.startsWith("image/") || cover.size>10*1024*1024)){
  alert("Cover must be an image no larger than 10MB.");
  return;
 }

 try{
  const fileRef=ref(storage,
   `submissions/${currentUser.uid}/${Date.now()}_${file.name}`);

  await uploadBytes(fileRef,file);
  const fileURL=await getDownloadURL(fileRef);

  let coverURL="";

  if(cover){
   const coverRef=ref(storage,
    `submission-covers/${currentUser.uid}/${Date.now()}_${cover.name}`);

   await uploadBytes(coverRef,cover);
   coverURL=await getDownloadURL(coverRef);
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

  alert("Your content has been submitted for review.");

  document.getElementById("submissionTitle").value="";
  document.getElementById("submissionOwner").value="";
  document.getElementById("submissionDescription").value="";
  document.getElementById("submissionFile").value="";
  document.getElementById("submissionCover").value="";
  document.getElementById("ownershipConfirm").checked=false;

 }catch(error){
  alert("Submission failed: "+error.code+" "+error.message);
 }
};


/* ADVERT PACKAGE */

window.selectAdvert=function(packageName,amount){
 if(!currentUser){
  alert("Please login first.");
  showPage("account");
  return;
 }

 selectedAdvertPackage=packageName;
 selectedAdvertAmount=amount;

 document.getElementById("paymentService").value="Advertisement";
 document.getElementById("paymentAmount").value=amount;

 showPage("payment");
};


/* COPY OPAY NUMBER */

window.copyAccount=async function(){
 try{
  await navigator.clipboard.writeText("6587578800");
  alert("OPay account number copied.");
 }catch(error){
  alert("Account number: 6587578800");
 }
};


/* PAYMENT SUBMISSION */

window.submitPayment=async function(){
 if(!currentUser){
  alert("Please login first.");
  showPage("account");
  return;
 }

 const service=document.getElementById("paymentService").value;
 const amount=Number(document.getElementById("paymentAmount").value);
 const transaction=document.getElementById("transactionReference").value.trim();
 const screenshot=document.getElementById("paymentScreenshot").files[0];

 if(!amount || amount<=0 || !transaction || !screenshot){
  alert("Enter the amount, transaction reference and payment screenshot.");
  return;
 }

 if(screenshot.size>10*1024*1024 || !screenshot.type.startsWith("image/")){
  alert("Payment screenshot must be an image no larger than 10MB.");
  return;
 }

 try{
  const fileRef=ref(storage,
   `payment-proofs/${currentUser.uid}/${Date.now()}_${screenshot.name}`);

  await uploadBytes(fileRef,screenshot);
  const screenshotURL=await getDownloadURL(fileRef);

  await addDoc(collection(db,"payments"),{
   uid:currentUser.uid,
   service:service,
   amount:amount,
   transactionReference:transaction,
   screenshotURL:screenshotURL,
   package:selectedAdvertPackage || "",
   status:"pending",
   createdAt:serverTimestamp()
  });

  alert("Payment proof submitted. Your payment will be reviewed by an administrator.");

  document.getElementById("transactionReference").value="";
  document.getElementById("paymentScreenshot").value="";

  loadPaymentHistory();

 }catch(error){
  alert("Payment submission failed: "+error.code+" "+error.message);
 }
};


/* PAYMENT HISTORY */

window.loadPaymentHistory=async function(){
 if(!currentUser) return;

 const container=document.getElementById("paymentHistory");

 container.innerHTML="<p>Loading payment history...</p>";

 try{
  const q=query(
   collection(db,"payments"),
   orderBy("createdAt","desc"),
   limit(50)
  );

  const snapshot=await getDocs(q);

  const ownPayments=snapshot.docs.filter(
   item=>item.data().uid===currentUser.uid
  );

  if(ownPayments.length===0){
   container.innerHTML="<p>No payment records found.</p>";
   return;
  }

  container.innerHTML=ownPayments.map(item=>{
   const payment=item.data();

   return `
    <div class="card">
     <h3>${escapeHTML(payment.service || "Payment")}</h3>
     <p>Amount: ₦${Number(payment.amount || 0).toLocaleString()}</p>
     <p>Reference: ${escapeHTML(payment.transactionReference || "")}</p>
     <p>Status: <span class="status">${escapeHTML(payment.status || "pending")}</span></p>
    </div>
   `;
  }).join("");

 }catch(error){
  container.innerHTML=
  "<p>Payment history error: "+escapeHTML(error.message)+"</p>";
 }
};


/* INITIAL CONTENT */

searchMovies("popular movies");
searchMusic("Afrobeats Nigeria");

</script>

</body>
</html>
