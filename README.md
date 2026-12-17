<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#10101d">
<title>StoryVerse Easy Download</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#10101d;
color:white;
padding-bottom:75px;
}

header{
background:#19192a;
padding:17px;
display:flex;
justify-content:space-between;
align-items:center;
position:sticky;
top:0;
z-index:100;
}

.logo{
font-size:21px;
font-weight:bold;
color:#a78bfa;
}

.logo span{
color:#20d995;
}

button{
border:none;
cursor:pointer;
}

.login-btn{
background:#7654ed;
color:white;
padding:10px 15px;
border-radius:8px;
}

.hero{
padding:25px 17px;
background:linear-gradient(130deg,#27204c,#102b30);
}

.hero h1{
font-size:27px;
margin-bottom:10px;
}

.hero p{
color:#c6c6d5;
line-height:1.6;
}

.search{
padding:17px;
}

.search input{
width:100%;
padding:14px;
border-radius:10px;
border:none;
background:#252538;
color:white;
outline:none;
}

.section{
padding:15px;
}

.section-title{
display:flex;
justify-content:space-between;
align-items:center;
margin-bottom:15px;
}

.section-title h2{
font-size:19px;
}

.section-title button{
background:transparent;
color:#a78bfa;
}

.grid{
display:grid;
grid-template-columns:repeat(2,1fr);
gap:13px;
}

.card{
background:#1c1c2d;
border-radius:12px;
overflow:hidden;
}

.card img{
width:100%;
height:190px;
object-fit:cover;
background:#29293c;
}

.card-info{
padding:10px;
}

.card h3{
font-size:14px;
margin-bottom:7px;
}

.card p{
font-size:12px;
color:#aaa;
margin-bottom:8px;
}

.action{
background:#7451e8;
color:white;
width:100%;
padding:10px;
border-radius:7px;
margin-top:5px;
}

.green{
background:#13a873;
}

.tabs{
display:flex;
gap:9px;
overflow-x:auto;
padding:10px 15px;
}

.tabs button{
background:#29293c;
color:white;
padding:10px 15px;
border-radius:20px;
white-space:nowrap;
}

.tabs button.active{
background:#7451e8;
}

.panel{
display:none;
}

.panel.active{
display:block;
}

.form-box{
background:#1c1c2d;
padding:17px;
border-radius:12px;
margin:15px;
}

.form-box input,
.form-box textarea,
.form-box select{
width:100%;
padding:12px;
margin:8px 0;
border:none;
border-radius:8px;
background:#29293c;
color:white;
outline:none;
}

.form-box textarea{
min-height:90px;
}

.post{
background:#202035;
padding:15px;
border-radius:12px;
margin-bottom:12px;
}

.post p{
color:#ddd;
line-height:1.6;
margin:10px 0;
}

.post small{
color:#aaa;
}

.empty{
text-align:center;
padding:30px;
color:#aaa;
}

footer{
text-align:center;
padding:20px;
color:#888;
font-size:12px;
}

.bottom-nav{
position:fixed;
bottom:0;
left:0;
right:0;
background:#19192a;
display:flex;
justify-content:space-around;
padding:12px 3px;
z-index:200;
border-top:1px solid #333;
}

.bottom-nav button{
background:none;
color:#aaa;
font-size:11px;
display:flex;
flex-direction:column;
align-items:center;
gap:5px;
}

.bottom-nav button.active{
color:#a78bfa;
}

.bottom-nav b{
font-size:19px;
}

.modal{
display:none;
position:fixed;
inset:0;
background:#000d;
z-index:500;
overflow:auto;
padding:25px 15px;
}

.modal-box{
background:#202035;
padding:20px;
border-radius:13px;
max-width:420px;
margin:40px auto;
}

.close{
float:right;
background:#e44;
color:white;
padding:7px 12px;
border-radius:6px;
}

.modal-box input{
width:100%;
padding:12px;
margin:8px 0;
background:#303047;
border:none;
border-radius:7px;
color:white;
}

a{
text-decoration:none;
}

@media(min-width:700px){
.grid{
grid-template-columns:repeat(4,1fr);
}

.hero{
padding:50px;
}
}
</style>
</head>

<body>

<header>
<div class="logo">StoryVerse <span>Easy Download</span></div>
<button class="login-btn" onclick="openAuth()">Login</button>
</header>

<div class="hero">
<h1>Welcome to StoryVerse 🎬</h1>
<p>
Discover movies, explore music, watch trailers,
share your posts and promote your business.
Everything in one place!
</p>
</div>

<div class="search">
<input id="searchInput"
placeholder="Search movies, music and artists..."
oninput="searchContent()">
</div>

<div class="tabs">
<button class="active" onclick="showPanel('home',this)">Home</button>
<button onclick="showPanel('movies',this)">🎬 Movies</button>
<button onclick="showPanel('music',this)">🎵 Music</button>
<button onclick="showPanel('posts',this)">📝 Posts</button>
<button onclick="showPanel('advertise',this)">📢 Advertise</button>
<button onclick="showPanel('account',this)">👤 Account</button>
</div>

<!-- HOME -->

<div id="home" class="panel active">

<div class="section">
<div class="section-title">
<h2>🔥 Trending Movies</h2>
<button onclick="showPanel('movies')">See all</button>
</div>
<div class="grid" id="homeMovies"></div>
</div>

<div class="section">
<div class="section-title">
<h2>🎵 Popular Music</h2>
<button onclick="showPanel('music')">See all</button>
</div>
<div class="grid" id="homeMusic"></div>
</div>

<div class="section">
<h2>📝 Community Posts</h2>
<div id="homePosts"></div>
</div>

</div>

<!-- MOVIES -->

<div id="movies" class="panel">

<div class="section">
<h2>🎬 Discover Movies</h2>
<p style="color:#aaa;margin:10px 0">
Automatically updated movie discoveries.
</p>
<div class="grid" id="movieList"></div>
</div>

</div>

<!-- MUSIC -->

<div id="music" class="panel">

<div class="section">
<h2>🎵 Discover Music</h2>
<p style="color:#aaa;margin:10px 0">
Explore music and listen to available previews.
</p>
<div class="grid" id="musicList"></div>
</div>

</div>

<!-- POSTS -->

<div id="posts" class="panel">

<div class="section">
<h2>📝 StoryVerse Community</h2>
</div>

<div class="form-box">
<h3>Create a Post</h3>
<textarea id="postText" placeholder="What would you like to share?"></textarea>
<button class="action" onclick="createPost()">Publish Post</button>
</div>

<div class="section" id="postList"></div>

</div>

<!-- ADVERTISE -->

<div id="advertise" class="panel">

<div class="section">
<h2>📢 Advertise With StoryVerse</h2>
<p style="color:#aaa;margin-top:10px">
Promote your business, products, music or services
to our community.
</p>
</div>

<div class="form-box">
<h3>Advertisement Packages</h3>

<p>1 Day - ₦1,000</p>
<p>3 Days - ₦2,000</p>
<p>7 Days - ₦5,000</p>
<p>14 Days - ₦8,000</p>
<p>30 Days - ₦15,000</p>

<hr style="margin:15px 0;border-color:#444">

<h3>Submit Advertisement</h3>

<input id="adName" placeholder="Business / Advertiser Name">

<input id="adTitle" placeholder="Advertisement Title">

<textarea id="adDescription"
placeholder="Describe your advertisement"></textarea>

<input id="adLink" placeholder="Website or WhatsApp link">

<select id="adPackage">
<option value="1000">1 Day - ₦1,000</option>
<option value="2000">3 Days - ₦2,000</option>
<option value="5000">7 Days - ₦5,000</option>
<option value="8000">14 Days - ₦8,000</option>
<option value="15000">30 Days - ₦15,000</option>
</select>

<button class="action" onclick="submitAd()">
Submit Advertisement
</button>

</div>

</div>

<!-- ACCOUNT -->

<div id="account" class="panel">

<div class="form-box">
<h2>👤 My Account</h2>

<div id="accountInfo">
<p style="color:#aaa;margin-top:10px">
Please login or register to access your account.
</p>
</div>

<button class="action" onclick="openAuth()">Login / Register</button>

<button class="action" onclick="logout()" style="background:#b83232">
Logout
</button>
</div>

</div>

<footer>
<p>© 2026 StoryVerse Easy Download</p>
<p>Download • Share • Promote</p>
</footer>

<!-- AUTH MODAL -->

<div class="modal" id="authModal">
<div class="modal-box">

<button class="close" onclick="closeAuth()">X</button>

<h2>StoryVerse Account</h2>

<input id="authName" placeholder="Full Name">

<input id="authEmail" type="email" placeholder="Email Address">

<input id="authPassword" type="password" placeholder="Password">

<button class="action" onclick="registerUser()">Create Account</button>

<button class="action green" onclick="loginUser()">Login</button>

</div>
</div>

<!-- DETAILS MODAL -->

<div class="modal" id="detailsModal">
<div class="modal-box">
<button class="close" onclick="closeDetails()">X</button>
<div id="detailsContent"></div>
</div>
</div>

<!-- BOTTOM NAVIGATION -->

<div class="bottom-nav">
<button class="active" onclick="showPanel('home',this)">
<b>⌂</b>Home
</button>

<button onclick="showPanel('movies',this)">
<b>🎬</b>Movies
</button>

<button onclick="showPanel('music',this)">
<b>🎵</b>Music
</button>

<button onclick="showPanel('posts',this)">
<b>📝</b>Posts
</button>

<button onclick="showPanel('account',this)">
<b>👤</b>Account
</button>
</div>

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
getDocs,
query,
orderBy,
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
apiKey:"YOUR_FIREBASE_API_KEY",
authDomain:"YOUR_PROJECT.firebaseapp.com",
projectId:"YOUR_PROJECT_ID",
storageBucket:"YOUR_PROJECT.firebasestorage.app",
messagingSenderId:"YOUR_SENDER_ID",
appId:"YOUR_APP_ID"
};

const app=initializeApp(firebaseConfig);
const auth=getAuth(app);
const db=getFirestore(app);
const storage=getStorage(app);


/* MOVIE API */

const TMDB_KEY="YOUR_TMDB_API_KEY";

const IMG="https://image.tmdb.org/t/p/w500";

let currentUser=null;
let isAdmin=false;

let movies=[];
let music=[];


/* NAVIGATION */

window.showPanel=function(id,btn){

document.querySelectorAll(".panel").forEach(p=>{
p.classList.remove("active");
});

document.getElementById(id).classList.add("active");

document.querySelectorAll(".bottom-nav button")
.forEach(b=>b.classList.remove("active"));

if(btn && btn.parentElement?.classList.contains("bottom-nav")){
btn.classList.add("active");
}

window.scrollTo(0,0);

};


/* AUTH */

window.openAuth=()=>{
document.getElementById("authModal").style.display="block";
};

window.closeAuth=()=>{
document.getElementById("authModal").style.display="none";
};

window.registerUser=async()=>{

const name=document.getElementById("authName").value;
const email=document.getElementById("authEmail").value;
const password=document.getElementById("authPassword").value;

if(!name || !email || !password){
alert("Complete all fields");
return;
}

try{

const result=await createUserWithEmailAndPassword(
auth,email,password
);

await setDoc(doc(db,"users",result.user.uid),{
uid:result.user.uid,
fullName:name,
email:email,
role:"user",
createdAt:serverTimestamp()
});

alert("Registration successful!");
closeAuth();

}catch(e){
alert(e.message);
}

};

window.loginUser=async()=>{

const email=document.getElementById("authEmail").value;
const password=document.getElementById("authPassword").value;

try{

await signInWithEmailAndPassword(auth,email,password);

closeAuth();

alert("Login successful!");

}catch(e){
alert(e.message);
}

};

window.logout=async()=>{
await signOut(auth);
alert("Logged out");
};


/* CHECK USER */

onAuthStateChanged(auth,async user=>{

currentUser=user;
isAdmin=false;

if(user){

const snap=await getDoc(doc(db,"users",user.uid));

if(snap.exists()){

const data=snap.data();

isAdmin=data.role==="admin";

document.getElementById("accountInfo").innerHTML=`
<h3>${escapeHTML(data.fullName||"User")}</h3>
<p>${escapeHTML(data.email||"")}</p>
<p>Account: Active</p>
`;

}

}else{

document.getElementById("accountInfo").innerHTML=
"<p>Please login to continue.</p>";

}

});


/* MOVIES AUTOMATIC DISCOVERY */

async function loadMovies(){

if(!TMDB_KEY || TMDB_KEY==="YOUR_TMDB_API_KEY"){

document.getElementById("movieList").innerHTML=
'<p class="empty">Add your TMDB API key to activate automatic movie discovery.</p>';

return;
}

try{

const response=await fetch(
`https://api.themoviedb.org/3/movie/popular?api_key=${TMDB_KEY}&language=en-US&page=1`
);

if(!response.ok)throw new Error("Movie service unavailable");

const data=await response.json();

movies=data.results||[];

displayMovies();

}catch(e){

console.error(e);

document.getElementById("movieList").innerHTML=
'<p class="empty">Unable to load movies. Please try again.</p>';

}

}


function displayMovies(){

const html=movies.map(m=>`

<div class="card">

<img src="${m.poster_path?IMG+m.poster_path:""}"
alt="Movie poster">

<div class="card-info">

<h3>${escapeHTML(m.title)}</h3>

<p>⭐ ${m.vote_average||"N/A"}</p>

<button class="action"
onclick="movieDetails(${m.id})">
View Movie
</button>

</div>
</div>

`).join("");

document.getElementById("movieList").innerHTML=html;

document.getElementById("homeMovies").innerHTML=
html.slice(0,4000);

}


window.movieDetails=async id=>{

const movie=movies.find(m=>m.id===id);

if(!movie)return;

let trailer="";

try{

const r=await fetch(
`https://api.themoviedb.org/3/movie/${id}/videos?api_key=${TMDB_KEY}`
);

const d=await r.json();

const video=d.results?.find(v=>
v.site==="YouTube" &&
v.type==="Trailer"
);

if(video)trailer=video.key;

}catch(e){}

document.getElementById("detailsContent").innerHTML=`

<img style="width:100%;border-radius:10px"
src="${IMG+movie.poster_path}">

<h2 style="margin:15px 0">${escapeHTML(movie.title)}</h2>

<p>${escapeHTML(movie.overview||"No description available.")}</p>

<p style="margin:10px 0">Release: ${escapeHTML(movie.release_date||"")}</p>

${trailer?`
<a target="_blank" rel="noopener"
href="https://www.youtube.com/watch?v=${trailer}">
<button class="action">▶ Watch Trailer</button>
</a>`:""}

<a target="_blank" rel="noopener"
href="https://www.themoviedb.org/movie/${id}">
<button class="action green">View Movie Sources</button>
</a>

`;

document.getElementById("detailsModal").style.display="block";

};

window.closeDetails=()=>{
document.getElementById("detailsModal").style.display="none";
};


/* MUSIC AUTOMATIC DISCOVERY */

async function loadMusic(){

try{

const response=await fetch(
"https://itunes.apple.com/search?term=afrobeats&entity=song&limit=20"
);

const data=await response.json();

music=data.results||[];

displayMusic();

}catch(e){

document.getElementById("musicList").innerHTML=
'<p class="empty">Unable to load music.</p>';

}

}


function displayMusic(){

const html=music.map((m,i)=>`

<div class="card">

<img src="${m.artworkUrl100||""}" alt="Album artwork">

<div class="card-info">

<h3>${escapeHTML(m.trackName||"Unknown Song")}</h3>

<p>${escapeHTML(m.artistName||"Unknown Artist")}</p>

${m.previewUrl?`
<audio controls style="width:100%">
<source src="${m.previewUrl}">
</audio>`:""}

<a target="_blank" rel="noopener"
href="${m.trackViewUrl||"#"}">
<button class="action green">Open Music</button>
</a>

</div>
</div>

`).join("");

document.getElementById("musicList").innerHTML=html;

document.getElementById("homeMusic").innerHTML=
html.slice(0,4000);

}


/* SOCIAL POSTS */

window.createPost=async()=>{

if(!currentUser){
alert("Please login first");
return;
}

const text=document.getElementById("postText").value.trim();

if(!text){
alert("Write something first");
return;
}

try{

await addDoc(collection(db,"posts"),{
uid:currentUser.uid,
text:text,
createdAt:serverTimestamp()
});

document.getElementById("postText").value="";

alert("Post published!");

loadPosts();

}catch(e){
alert(e.message);
}

};


async function loadPosts(){

try{

const snap=await getDocs(
query(collection(db,"posts"),orderBy("createdAt","desc"))
);

let html="";

snap.forEach(d=>{

const p=d.data();

html+=`

<div class="post">

<small>StoryVerse Community</small>

<p>${escapeHTML(p.text)}</p>

<small>Community Post</small>

</div>

`;

});

document.getElementById("postList").innerHTML=
html||'<p class="empty">No posts yet.</p>';

document.getElementById("homePosts").innerHTML=
html.slice(0,2500);

}catch(e){
console.error(e);
}

}


/* ADVERTISEMENT SUBMISSION */

window.submitAd=async()=>{

if(!currentUser){
alert("Login before submitting an advertisement");
return;
}

const name=document.getElementById("adName").value;
const title=document.getElementById("adTitle").value;
const description=document.getElementById("adDescription").value;
const link=document.getElementById("adLink").value;
const amount=Number(document.getElementById("adPackage").value);

if(!name || !title || !description){
alert("Complete the advertisement form");
return;
}

try{

await addDoc(collection(db,"advertisements"),{

uid:currentUser.uid,
name,
title,
description,
link,
amount,
status:"pending",
createdAt:serverTimestamp()

});

alert("Advertisement submitted. Awaiting admin approval.");

}catch(e){
alert(e.message);
}

};


/* SEARCH */

window.searchContent=function(){

const term=document.getElementById("searchInput")
.value.toLowerCase();

document.querySelectorAll(".card").forEach(card=>{

card.style.display=
card.innerText.toLowerCase().includes(term)
?"block":"none";

});

};


/* SECURITY: ESCAPE USER TEXT */

function escapeHTML(value){

return String(value??"").replace(/[&<>"']/g,c=>({
"&":"&amp;",
"<":"&lt;",
">":"&gt;",
'"':"&quot;",
"'":"&#39;"
}[c]));

}


/* INITIAL LOAD */

loadMovies();
loadMusic();
loadPosts();

</script>

</body>
</html>
