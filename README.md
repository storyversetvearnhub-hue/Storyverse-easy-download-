<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<meta name="theme-color" content="#071b16">
<title>StoryVerse Easy Download</title>

<style>
:root{
 --bg:#071b16;
 --card:#102820;
 --green:#20d47b;
 --white:#fff;
 --muted:#a8bdb3;
 --border:#244638;
}

*{
 box-sizing:border-box;
 margin:0;
 padding:0;
 font-family:Arial,sans-serif;
}

html{
 scroll-behavior:smooth;
}

body{
 background:var(--bg);
 color:var(--white);
 width:100%;
 min-height:100vh;
 padding-bottom:85px;
}

header{
 height:60px;
 background:#0b2119;
 display:flex;
 justify-content:space-between;
 align-items:center;
 padding:0 15px;
 position:sticky;
 top:0;
 z-index:100;
 border-bottom:1px solid var(--border);
}

.logo{
 color:var(--green);
 font-size:19px;
 font-weight:bold;
}

.header-btn{
 background:var(--green);
 color:#062016;
 border:0;
 border-radius:8px;
 padding:10px 13px;
 font-weight:bold;
}

.container{
 width:100%;
 max-width:480px;
 margin:auto;
 padding:14px;
}

.page{
 display:none;
}

.page.active{
 display:block;
}

h2{
 font-size:21px;
 margin:12px 0;
}

h3{
 font-size:16px;
 margin-bottom:8px;
}

p{
 color:var(--muted);
 line-height:1.5;
 font-size:14px;
}

.card{
 background:var(--card);
 border:1px solid var(--border);
 border-radius:14px;
 padding:15px;
 margin-bottom:14px;
}

input,textarea,select{
 display:block;
 width:100%;
 padding:14px;
 margin:9px 0;
 border:1px solid var(--border);
 border-radius:10px;
 background:#091d16;
 color:white;
 font-size:15px;
 outline:none;
}

input[type="checkbox"]{
 display:inline-block;
 width:auto;
 margin-right:7px;
}

input[type="file"]{
 font-size:13px;
}

textarea{
 min-height:100px;
 resize:vertical;
}

button{
 cursor:pointer;
}

.btn{
 display:block;
 width:100%;
 padding:14px;
 border:0;
 border-radius:10px;
 background:var(--green);
 color:#062016;
 font-weight:bold;
 font-size:15px;
 margin-top:10px;
}

.btn-secondary{
 background:#1d4937;
 color:white;
}

.btn-danger{
 background:#a83232;
 color:white;
}

.hidden{
 display:none!important;
}

.muted{
 color:var(--muted);
}

.small{
 font-size:12px;
}

.tabs{
 display:flex;
 gap:8px;
 overflow-x:auto;
 padding:8px 0 12px;
}

.tab{
 background:#15372c;
 border:1px solid var(--border);
 padding:11px 15px;
 border-radius:25px;
 white-space:nowrap;
 color:white;
}

.tab.active{
 background:var(--green);
 color:#062016;
 font-weight:bold;
}

/* PHONE MOVIE AND MUSIC CARDS */

.media-card{
 background:var(--card);
 border:1px solid var(--border);
 border-radius:13px;
 padding:12px;
 margin-bottom:13px;
 width:100%;
 overflow:hidden;
}

.media-card img{
 width:100%;
 height:auto;
 max-height:350px;
 aspect-ratio:16/10;
 object-fit:cover;
 border-radius:9px;
 background:#000;
}

.media-card h3{
 margin-top:10px;
 font-size:16px;
}

.media-card p{
 margin-top:5px;
}

.media-card a{
 display:block;
 background:var(--green);
 color:#062016;
 text-decoration:none;
 text-align:center;
 padding:13px;
 border-radius:9px;
 font-weight:bold;
 margin-top:12px;
}

.media-card audio{
 width:100%;
 margin-top:12px;
}

.post{
 background:var(--card);
 border:1px solid var(--border);
 border-radius:13px;
 padding:13px;
 margin-bottom:13px;
}

.post video,
.post img{
 width:100%;
 max-height:450px;
 object-fit:contain;
 background:#000;
 border-radius:10px;
 margin-top:10px;
}

.notice{
 background:#173a2c;
 border:1px solid #286247;
 padding:12px;
 border-radius:10px;
 margin:12px 0;
 font-size:13px;
 color:#d4eee0;
}

.price{
 color:var(--green);
 font-size:24px;
 font-weight:bold;
 margin:10px 0;
}

.status{
 color:#ffd166;
}

.bottom-nav{
 position:fixed;
 bottom:0;
 left:0;
 right:0;
 width:100%;
 background:#0b2119;
 border-top:1px solid var(--border);
 display:flex;
 justify-content:space-around;
 align-items:center;
 padding:9px 2px calc(9px + env(safe-area-inset-bottom));
 z-index:200;
}

.nav-item{
 background:none;
 border:0;
 color:var(--muted);
 font-size:10px;
 display:flex;
 flex-direction:column;
 align-items:center;
 gap:4px;
 flex:1;
}

.nav-item span{
 font-size:21px;
}

.nav-item.active{
 color:var(--green);
 font-weight:bold;
}

footer{
 text-align:center;
 padding:20px;
 font-size:12px;
 color:var(--muted);
}

@media(min-width:600px){
 .container{
  max-width:480px;
 }
}

</style>
</head>

<body>

<header>
 <div class="logo">🎬 StoryVerse</div>
 <button class="header-btn" onclick="showPage('account')">Account</button>
</header>

<main class="container">

<!-- HOME -->
<section class="page active" id="home">

 <div class="card">
  <h2>Welcome to StoryVerse</h2>
  <p>Discover movies, listen to music, share content and promote your work.</p>
  <button class="btn" id="homeLoginBtn" onclick="showPage('account')">
   Login / Create Account
  </button>
 </div>

 <div class="card">
  <h3>🎬 Movies</h3>
  <p>Find movie listings and explore titles.</p>
  <button class="btn" onclick="showPage('movies')">Explore Movies</button>
 </div>

 <div class="card">
  <h3>🎵 Music</h3>
  <p>Discover songs and listen to available previews.</p>
  <button class="btn" onclick="showPage('music')">Explore Music</button>
 </div>

 <div class="card">
  <h3>👥 Community</h3>
  <p>Share updates, pictures and videos.</p>
  <button class="btn" onclick="showPage('community')">Open Community</button>
 </div>

 <div class="card">
  <h3>📢 Advertise</h3>
  <p>Promote your content on StoryVerse.</p>
  <button class="btn" onclick="showPage('advert')">Promote Now</button>
 </div>

</section>

<!-- MOVIES -->
<section class="page" id="movies">

 <h2>🎬 Movies</h2>
 <p>Search movie listings.</p>

 <input id="movieSearch" placeholder="Enter movie name">

 <button class="btn" onclick="searchMovies()">Search Movies</button>

 <div class="tabs">
  <button class="tab" onclick="movieQuick('Action movies')">Action</button>
  <button class="tab" onclick="movieQuick('Comedy movies')">Comedy</button>
  <button class="tab" onclick="movieQuick('Nollywood movies')">Nollywood</button>
  <button class="tab" onclick="movieQuick('Drama movies')">Drama</button>
 </div>

 <div id="movieResults">
  <p>Loading movies...</p>
 </div>

</section>

<!-- MUSIC -->
<section class="page" id="music">

 <h2>🎵 Music</h2>
 <p>Discover music and listen to available previews.</p>

 <input id="musicSearch" placeholder="Enter song or artist">

 <button class="btn" onclick="searchMusic()">Search Music</button>

 <div class="tabs">
  <button class="tab" onclick="musicQuick('Afrobeats')">Afrobeats</button>
  <button class="tab" onclick="musicQuick('Nigerian music')">Nigerian</button>
  <button class="tab" onclick="musicQuick('Gospel')">Gospel</button>
  <button class="tab" onclick="musicQuick('Hip Hop')">Hip Hop</button>
 </div>

 <div id="musicResults">
  <p>Loading music...</p>
 </div>

</section>

<!-- COMMUNITY -->
<section class="page" id="community">

 <h2>👥 Community</h2>

 <div class="card">
  <h3>Create a Post</h3>

  <textarea id="postText" placeholder="What's on your mind?"></textarea>

  <label class="small">Choose a picture or video</label>
  <input type="file" id="postFile" accept="image/*,video/*">

  <button class="btn" onclick="createPost()">Publish Post</button>
 </div>

 <h3>Latest Posts</h3>
 <div id="postsList">
  <p>Loading posts...</p>
 </div>

</section>

<!-- SUBMIT -->
<section class="page" id="submit">

 <h2>📤 Submit Content</h2>

 <div class="notice">
  Only upload content you own or have permission to distribute.
 </div>

 <div class="card">

  <label>Content Type</label>
  <select id="submissionType">
   <option value="Movie">Movie</option>
   <option value="Music">Music</option>
  </select>

  <input id="submissionTitle" placeholder="Content title">
  <input id="submissionOwner" placeholder="Owner or artist">

  <textarea id="submissionDescription" placeholder="Description"></textarea>

  <label>Upload movie or music file</label>
  <input type="file" id="submissionFile" accept="audio/*,video/*">

  <label>Cover image (optional)</label>
  <input type="file" id="submissionCover" accept="image/*">

  <p class="small">
   <label>
    <input type="checkbox" id="ownershipConfirm">
    I own this content or have permission to submit it.
   </label>
  </p>

  <button class="btn" onclick="submitContent()">Submit Content</button>

 </div>

</section>

<!-- ADVERT -->
<section class="page" id="advert">

 <h2>📢 Advertising Packages</h2>

 <div class="card">
  <h3>1 Day Promotion</h3>
  <div class="price">₦1,000</div>
  <button class="btn" onclick="selectAdvert('1 Day',1000)">Choose Package</button>
 </div>

 <div class="card">
  <h3>3 Days Promotion</h3>
  <div class="price">₦2,000</div>
  <button class="btn" onclick="selectAdvert('3 Days',2000)">Choose Package</button>
 </div>

 <div class="card">
  <h3>7 Days Promotion</h3>
  <div class="price">₦5,000</div>
  <button class="btn" onclick="selectAdvert('7 Days',5000)">Choose Package</button>
 </div>

 <div class="card">
  <h3>14 Days Promotion</h3>
  <div class="price">₦8,000</div>
  <button class="btn" onclick="selectAdvert('14 Days',8000)">Choose Package</button>
 </div>

 <div class="card">
  <h3>30 Days Promotion</h3>
  <div class="price">₦15,000</div>
  <button class="btn" onclick="selectAdvert('30 Days',15000)">Choose Package</button>
 </div>

</section>

<!-- PAYMENT -->
<section class="page" id="payment">

 <h2>💳 Payment</h2>

 <div class="card">
  <h3>OPay Account</h3>
  <p>Bank: OPay</p>
  <h2>6587578800</h2>
  <button class="btn" onclick="copyAccount()">Copy Account Number</button>

  <div class="notice">
   Confirm the beneficiary name displayed by OPay before making payment.
  </div>
 </div>

 <div class="card">

  <h3>Submit Payment Proof</h3>

  <label>Service</label>
  <select id="paymentService">
   <option>Advertisement</option>
   <option>Sponsored Post</option>
   <option>Featured Music</option>
   <option>Featured Movie</option>
   <option>Premium Membership</option>
  </select>

  <input type="number" id="paymentAmount" placeholder="Amount in Naira">

  <input id="transactionReference" placeholder="Transaction reference">

  <label>Payment screenshot</label>
  <input type="file" id="paymentScreenshot" accept="image/*">

  <button class="btn" onclick="submitPayment()">Submit Payment</button>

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

  <input id="authName" class="hidden" placeholder="Full name">
  <input id="authEmail" type="email" placeholder="Email address">
  <input id="authPassword" type="password" placeholder="Password">

  <button class="btn" id="authSubmit" onclick="authenticate()">Login</button>

  <p id="authMessage" class="small"></p>

 </div>

 <div class="card hidden" id="profileBox">

  <h3>My Profile</h3>
  <p id="profileName"></p>
  <p id="profileEmail"></p>

  <button class="btn" onclick="showPage('payment')">Make Payment</button>
  <button class="btn btn-secondary" onclick="loadPaymentHistory()">Payment History</button>
  <button class="btn btn-danger" onclick="logout()">Logout</button>

 </div>

 <div class="card">
  <h3>Payment History</h3>
  <div id="paymentHistory">
   <p>Login to view payment history.</p>
  </div>
 </div>

</section>

</main>

<footer>
 StoryVerse Easy Download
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

import {initializeApp}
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
 where,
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

const app=initializeApp(firebaseConfig);
const auth=getAuth(app);
const db=getFirestore(app);
const storage=getStorage(app);

let currentUser=null;
let currentAuthMode="login";
let selectedAdvertPackage="";
let videoObserver=null;


function escapeHTML(value){
 return String(value??"").replace(/[&<>"']/g,c=>({
  "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#039;"
 })[c]);
}

function safeURL(value){
 try{
  const u=new URL(value);
  return ["https:","http:"].includes(u.protocol)?u.href:"";
 }catch{
  return "";
 }
}

function message(id,text){
 document.getElementById(id).textContent=text;
}


/* NAVIGATION */

window.showPage=function(page,button){

 document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));

 document.getElementById(page)?.classList.add("active");

 document.querySelectorAll(".nav-item").forEach(n=>n.classList.remove("active"));

 if(button?.classList.contains("nav-item")){
  button.classList.add("active");
 }else{
  document.querySelectorAll(".nav-item").forEach(n=>{
   if(n.getAttribute("onclick")?.includes("'"+page+"'")){
    n.classList.add("active");
   }
  });
 }

 if(page==="movies") searchMovies();
 if(page==="music") searchMusic();
 if(page==="community") loadPosts();
 if(page==="account" && currentUser) loadPaymentHistory();

 window.scrollTo(0,0);
};


/* LOGIN / REGISTRATION */

window.authMode=function(mode,button){

 currentAuthMode=mode;

 document.getElementById("authName").classList.toggle("hidden",mode!=="register");

 document.getElementById("authSubmit").textContent=
 mode==="register"?"Create Account":"Login";

 document.querySelectorAll("#authBox .tab").forEach(t=>t.classList.remove("active"));

 button?.classList.add("active");
};


window.authenticate=async function(){

 const email=document.getElementById("authEmail").value.trim();
 const password=document.getElementById("authPassword").value;
 const name=document.getElementById("authName").value.trim();

 if(!email || !password){
  message("authMessage","Enter your email and password.");
  return;
 }

 if(password.length<6){
  message("authMessage","Password must be at least 6 characters.");
  return;
 }

 try{

  if(currentAuthMode==="register"){

   if(!name){
    message("authMessage","Enter your full name.");
    return;
   }

   const result=await createUserWithEmailAndPassword(auth,email,password);

   await setDoc(doc(db,"users",result.user.uid),{
    uid:result.user.uid,
    name,
    email,
    balance:0,
    createdAt:serverTimestamp()
   });

   message("authMessage","Account created successfully.");

  }else{

   await signInWithEmailAndPassword(auth,email,password);

   message("authMessage","Login successful.");
  }

 }catch(error){
  message("authMessage",error.code+" : "+error.message);
 }

};


onAuthStateChanged(auth,async user=>{

 currentUser=user;

 const authBox=document.getElementById("authBox");
 const profileBox=document.getElementById("profileBox");
 const homeLoginBtn=document.getElementById("homeLoginBtn");

 if(user){

  authBox.classList.add("hidden");
  profileBox.classList.remove("hidden");
  homeLoginBtn.classList.add("hidden");

  try{

   const snap=await getDoc(doc(db,"users",user.uid));

   const data=snap.exists()?snap.data():{};

   document.getElementById("profileName").textContent=
   "Name: "+(data.name||user.email);

   document.getElementById("profileEmail").textContent=
   "Email: "+user.email;

  }catch(error){
   console.error(error);
  }

  loadPaymentHistory();

 }else{

  authBox.classList.remove("hidden");
  profileBox.classList.add("hidden");
  homeLoginBtn.classList.remove("hidden");

  document.getElementById("paymentHistory").innerHTML=
  "<p>Login to view payment history.</p>";
 }

});


window.logout=async function(){
 try{
  await signOut(auth);
  alert("Logged out successfully.");
  showPage("home");
 }catch(error){
  alert(error.message);
 }
};


/* MOVIES: NIGERIA FIRST, USA FALLBACK */

async function movieRequest(term,country){

 const url="https://itunes.apple.com/search?term="+
 encodeURIComponent(term)+
 "&media=movie&entity=movie&limit=30&country="+country;

 const response=await fetch(url);

 if(!response.ok) throw new Error("Movie catalogue unavailable.");

 return response.json();
}


window.searchMovies=async function(term){

 const box=document.getElementById("movieResults");

 term=term||document.getElementById("movieSearch").value.trim()||"popular movies";

 box.innerHTML="<p>Searching movies...</p>";

 try{

  let data=await movieRequest(term,"ng");

  if(!data.results?.length){
   data=await movieRequest(term,"us");
  }

  if(!data.results?.length){
   box.innerHTML="<p>No movies found. Try another movie name.</p>";
   return;
  }

  box.innerHTML=data.results.map(movie=>{

   const image=safeURL(movie.artworkUrl100);
   const link=safeURL(movie.trackViewUrl);

   return `
    <div class="media-card">
     ${image?`<img src="${escapeHTML(image)}" loading="lazy" alt="Movie poster">`:""}
     <h3>${escapeHTML(movie.trackName||"Movie")}</h3>
     <p>${escapeHTML(movie.longDescription||movie.shortDescription||"Movie listing.")}</p>
     ${link?`<a href="${escapeHTML(link)}" target="_blank" rel="noopener noreferrer">View Movie</a>`:""}
    </div>
   `;

  }).join("");

 }catch(error){

  console.error(error);

  box.innerHTML="<p>Unable to load movies. Check your internet and try again.</p>";

 }

};


window.movieQuick=function(term){
 document.getElementById("movieSearch").value=term;
 searchMovies(term);
};


/* MUSIC */

window.searchMusic=async function(term){

 const box=document.getElementById("musicResults");

 term=term||document.getElementById("musicSearch").value.trim()||"Afrobeats Nigeria";

 box.innerHTML="<p>Searching music...</p>";

 try{

  const url="https://itunes.apple.com/search?term="+
  encodeURIComponent(term)+
  "&media=music&entity=song&limit=30&country=ng";

  const response=await fetch(url);
  const data=await response.json();

  if(!data.results?.length){
   box.innerHTML="<p>No music found. Try another search.</p>";
   return;
  }

  box.innerHTML=data.results.map(song=>{

   const image=safeURL(song.artworkUrl100);
   const preview=safeURL(song.previewUrl);
   const link=safeURL(song.trackViewUrl);

   return `
    <div class="media-card">
     ${image?`<img src="${escapeHTML(image)}" alt="Music artwork" loading="lazy">`:""}
     <h3>${escapeHTML(song.trackName||"Unknown song")}</h3>
     <p>${escapeHTML(song.artistName||"Unknown artist")}</p>

     ${preview?`
      <audio controls preload="none">
       <source src="${escapeHTML(preview)}">
      </audio>
     `:"<p>No preview available.</p>"}

     ${link?`<a href="${escapeHTML(link)}" target="_blank" rel="noopener noreferrer">View Music</a>`:""}
    </div>
   `;

  }).join("");

 }catch(error){

  console.error(error);
  box.innerHTML="<p>Unable to load music. Try again.</p>";

 }

};


window.musicQuick=function(term){
 document.getElementById("musicSearch").value=term;
 searchMusic(term);
};


/* COMMUNITY POSTS */

window.createPost=async function(){

 if(!currentUser){
  alert("Login first.");
  showPage("account");
  return;
 }

 const textValue=document.getElementById("postText").value.trim();
 const file=document.getElementById("postFile").files[0];

 if(!textValue&&!file){
  alert("Write something or select a file.");
  return;
 }

 if(file){

  if(file.size>100*1024*1024){
   alert("Maximum upload size is 100MB.");
   return;
  }

  if(!file.type.startsWith("image/")&&!file.type.startsWith("video/")){
   alert("Only images and videos are allowed.");
   return;
  }

 }

 try{

  let mediaURL="";
  let mediaType="";

  if(file){

   const fileRef=ref(storage,
   "posts/"+currentUser.uid+"/"+Date.now()+"_"+file.name);

   await uploadBytes(fileRef,file);
   mediaURL=await getDownloadURL(fileRef);

   mediaType=file.type.startsWith("video/")?"video":"image";

  }

  const userSnap=await getDoc(doc(db,"users",currentUser.uid));
  const userData=userSnap.exists()?userSnap.data():{};

  await addDoc(collection(db,"posts"),{
   uid:currentUser.uid,
   name:userData.name||currentUser.email,
   text:textValue,
   mediaURL,
   mediaType,
   status:"published",
   createdAt:serverTimestamp()
  });

  document.getElementById("postText").value="";
  document.getElementById("postFile").value="";

  alert("Post published.");
  loadPosts();

 }catch(error){
  alert("Post failed: "+error.code+" "+error.message);
 }

};


function observeVideos(){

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


window.loadPosts=async function(){

 const box=document.getElementById("postsList");
 box.innerHTML="<p>Loading posts...</p>";

 try{

  const q=query(
   collection(db,"posts"),
   orderBy("createdAt","desc"),
   limit(40)
  );

  const snap=await getDocs(q);

  if(snap.empty){
   box.innerHTML="<p>No posts yet.</p>";
   return;
  }

  box.innerHTML=snap.docs.map(item=>{

   const post=item.data();
   const url=safeURL(post.mediaURL);

   let media="";

   if(url&&post.mediaType==="video"){

    media=`
     <video class="auto-video"
      src="${escapeHTML(url)}"
      autoplay muted loop playsinline controls
      preload="metadata"></video>
    `;

   }else if(url&&post.mediaType==="image"){

    media=`
     <img src="${escapeHTML(url)}" alt="Post image" loading="lazy">
    `;

   }

   return `
    <div class="post">
     <strong>${escapeHTML(post.name||"StoryVerse User")}</strong>
     <p>${escapeHTML(post.text||"")}</p>
     ${media}
    </div>
   `;

  }).join("");

  observeVideos();

 }catch(error){

  console.error(error);
  box.innerHTML="<p>Could not load posts: "+escapeHTML(error.message)+"</p>";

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

 if(!title||!owner||!file){
  alert("Complete all required fields.");
  return;
 }

 if(!document.getElementById("ownershipConfirm").checked){
  alert("Confirm ownership or permission.");
  return;
 }

 if(file.size>100*1024*1024){
  alert("Maximum file size is 100MB.");
  return;
 }

 if(type==="Movie"&&!file.type.startsWith("video/")){
  alert("Choose a video file.");
  return;
 }

 if(type==="Music"&&!file.type.startsWith("audio/")){
  alert("Choose an audio file.");
  return;
 }

 if(cover&&(!cover.type.startsWith("image/")||cover.size>10*1024*1024)){
  alert("Cover image must be 10MB or less.");
  return;
 }

 try{

  const fileRef=ref(storage,
   "submissions/"+currentUser.uid+"/"+Date.now()+"_"+file.name);

  await uploadBytes(fileRef,file);
  const fileURL=await getDownloadURL(fileRef);

  let coverURL="";

  if(cover){

   const coverRef=ref(storage,
   "submission-covers/"+currentUser.uid+"/"+Date.now()+"_"+cover.name);

   await uploadBytes(coverRef,cover);
   coverURL=await getDownloadURL(coverRef);

  }

  await addDoc(collection(db,"submissions"),{
   uid:currentUser.uid,
   type,
   title,
   owner,
   description,
   fileURL,
   coverURL,
   status:"pending",
   createdAt:serverTimestamp()
  });

  alert("Content submitted for administrator review.");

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


/* ADVERTISING */

window.selectAdvert=function(packageName,amount){

 if(!currentUser){
  alert("Login first.");
  showPage("account");
  return;
 }

 selectedAdvertPackage=packageName;

 document.getElementById("paymentService").value="Advertisement";
 document.getElementById("paymentAmount").value=amount;

 showPage("payment");

};


/* COPY OPAY ACCOUNT */

window.copyAccount=async function(){

 try{

  await navigator.clipboard.writeText("6587578800");
  alert("Account number copied.");

 }catch(error){

  alert("OPay account number: 6587578800");

 }

};


/* PAYMENT */

window.submitPayment=async function(){

 if(!currentUser){
  alert("Login first.");
  showPage("account");
  return;
 }

 const service=document.getElementById("paymentService").value;
 const amount=Number(document.getElementById("paymentAmount").value);
 const transaction=document.getElementById("transactionReference").value.trim();
 const screenshot=document.getElementById("paymentScreenshot").files[0];

 if(!amount||amount<=0||!transaction||!screenshot){
  alert("Complete the payment details.");
  return;
 }

 if(!screenshot.type.startsWith("image/")||screenshot.size>10*1024*1024){
  alert("Screenshot must be an image under 10MB.");
  return;
 }

 try{

  const fileRef=ref(storage,
   "payment-proofs/"+currentUser.uid+"/"+Date.now()+"_"+screenshot.name);

  await uploadBytes(fileRef,screenshot);
  const screenshotURL=await getDownloadURL(fileRef);

  await addDoc(collection(db,"payments"),{
   uid:currentUser.uid,
   service,
   amount,
   transactionReference:transaction,
   screenshotURL,
   package:selectedAdvertPackage,
   status:"pending",
   createdAt:serverTimestamp()
  });

  alert("Payment proof submitted. Please wait for administrator verification.");

  document.getElementById("transactionReference").value="";
  document.getElementById("paymentScreenshot").value="";

  loadPaymentHistory();

 }catch(error){

  alert("Payment failed: "+error.code+" "+error.message);

 }

};


/* PAYMENT HISTORY */

window.loadPaymentHistory=async function(){

 if(!currentUser) return;

 const box=document.getElementById("paymentHistory");

 box.innerHTML="<p>Loading payment history...</p>";

 try{

  const q=query(
   collection(db,"payments"),
   where("uid","==",currentUser.uid),
   orderBy("createdAt","desc"),
   limit(30)
  );

  const snap=await getDocs(q);

  if(snap.empty){
   box.innerHTML="<p>No payment records found.</p>";
   return;
  }

  box.innerHTML=snap.docs.map(item=>{

   const payment=item.data();

   return `
    <div class="card">
     <h3>${escapeHTML(payment.service||"Payment")}</h3>
     <p>Amount: ₦${Number(payment.amount||0).toLocaleString()}</p>
     <p>Reference: ${escapeHTML(payment.transactionReference||"")}</p>
     <p>Status: <span class="status">${escapeHTML(payment.status||"pending")}</span></p>
    </div>
   `;

  }).join("");

 }catch(error){

  box.innerHTML="<p>Payment history error: "+escapeHTML(error.message)+"</p>";

 }

};


/* START */

searchMovies("popular movies");
searchMusic("Afrobeats Nigeria");

</script>

</body>
</html>
