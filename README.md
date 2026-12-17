<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101827">
<title>StoryVerse Easy Download</title>

<style>
:root {
  --bg:#0b1220;
  --card:#151f30;
  --card2:#1c293d;
  --primary:#19c784;
  --primary-dark:#0fa56a;
  --text:#f5f7fb;
  --muted:#aab5c5;
  --border:#29374d;
  --danger:#ff5c6c;
  --yellow:#ffcc55;
}
*{box-sizing:border-box;margin:0;padding:0}
body{
  background:var(--bg);
  color:var(--text);
  font-family:Arial,sans-serif;
  padding-bottom:85px;
}
button,input,select,textarea{font:inherit}
button{cursor:pointer}
header{
  background:#101a2a;
  padding:17px;
  border-bottom:1px solid var(--border);
  position:sticky;
  top:0;
  z-index:10;
}
.header-inner{
  max-width:480px;
  margin:auto;
  display:flex;
  justify-content:space-between;
  align-items:center;
}
.logo{font-size:19px;font-weight:bold}
.logo span{color:var(--primary)}
.small-user{font-size:12px;color:var(--muted)}
.container{
  width:100%;
  max-width:480px;
  margin:auto;
  padding:15px;
}
.panel{
  background:var(--card);
  border:1px solid var(--border);
  padding:16px;
  border-radius:15px;
  margin-bottom:15px;
}
h2{font-size:19px;margin-bottom:13px}
h3{font-size:16px;margin-bottom:8px}
p{line-height:1.5}
.muted{color:var(--muted);font-size:13px}
.hidden{display:none!important}
.field{margin-bottom:13px}
label{
  display:block;
  font-size:13px;
  margin-bottom:7px;
  color:var(--muted);
}
input,select,textarea{
  width:100%;
  padding:13px;
  border-radius:9px;
  border:1px solid var(--border);
  background:#0d1727;
  color:white;
  outline:none;
}
textarea{min-height:90px;resize:vertical}
input:focus,select:focus,textarea:focus{border-color:var(--primary)}
.btn{
  border:0;
  border-radius:9px;
  padding:13px 15px;
  background:var(--primary);
  color:#071b13;
  font-weight:bold;
  width:100%;
}
.btn:active{transform:scale(.98)}
.btn.secondary{
  background:var(--card2);
  color:white;
  border:1px solid var(--border);
}
.btn.danger{background:var(--danger);color:white}
.btn.yellow{background:var(--yellow);color:#241900}
.btn.small{width:auto;padding:9px 12px;font-size:12px}
.btn-row{display:flex;gap:8px;margin-top:10px}
.btn-row .btn{flex:1}
.notice{
  padding:12px;
  border-radius:9px;
  background:#123b2c;
  color:#8ff5c5;
  font-size:13px;
  margin-bottom:12px;
  overflow-wrap:anywhere;
}
.notice.error{background:#421d29;color:#ffb2bd}
.hero{
  background:linear-gradient(135deg,#123c32,#172b46);
  border-radius:16px;
  padding:22px 17px;
  margin-bottom:16px;
}
.hero h2{font-size:24px}
.hero span{color:var(--primary)}
.stats{
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:10px;
  margin-top:15px;
}
.stat{
  background:#0e1b2b;
  border:1px solid var(--border);
  border-radius:10px;
  padding:13px;
}
.stat strong{display:block;font-size:19px;color:var(--primary)}
.stat small{color:var(--muted)}
.tabs{
  display:flex;
  gap:8px;
  overflow-x:auto;
  padding-bottom:5px;
  margin-bottom:14px;
}
.tabs button{
  flex-shrink:0;
  border:1px solid var(--border);
  background:var(--card2);
  color:white;
  padding:10px 13px;
  border-radius:20px;
  font-size:12px;
}
.tabs button.active{
  background:var(--primary);
  color:#062015;
  border-color:var(--primary);
  font-weight:bold;
}
.media-card{
  background:var(--card);
  border:1px solid var(--border);
  padding:11px;
  border-radius:12px;
  display:flex;
  gap:12px;
  margin-bottom:11px;
}
.media-card img{
  width:105px;
  height:135px;
  object-fit:cover;
  border-radius:8px;
  background:#253248;
}
.media-info{flex:1;min-width:0}
.media-info h3{font-size:14px;line-height:1.4}
.media-info p{font-size:12px;color:var(--muted);margin:5px 0}
.media-info a{
  display:inline-block;
  margin-top:7px;
  color:var(--primary);
  font-size:12px;
}
.media-info audio{width:100%;margin-top:8px}
.post{
  border:1px solid var(--border);
  background:#101a29;
  padding:13px;
  border-radius:12px;
  margin-bottom:12px;
}
.post img,.post video{
  width:100%;
  max-height:300px;
  object-fit:contain;
  border-radius:9px;
  margin-top:10px;
  background:#05090f;
}
.post video{max-height:350px}
.post-meta{font-size:12px;color:var(--muted);margin-bottom:8px}
.badge{
  display:inline-block;
  padding:5px 9px;
  border-radius:20px;
  font-size:11px;
  background:#3c3420;
  color:var(--yellow);
}
.bottom-nav{
  position:fixed;
  bottom:0;
  left:0;
  right:0;
  background:#101a2a;
  border-top:1px solid var(--border);
  display:flex;
  justify-content:space-around;
  padding:9px 2px calc(9px + env(safe-area-inset-bottom));
  z-index:20;
}
.bottom-nav button{
  background:none;
  border:0;
  color:var(--muted);
  font-size:10px;
  display:flex;
  flex-direction:column;
  gap:4px;
  align-items:center;
}
.bottom-nav button span{font-size:19px}
.bottom-nav button.active{color:var(--primary)}
.account-line{
  display:flex;
  justify-content:space-between;
  gap:10px;
  padding:11px 0;
  border-bottom:1px solid var(--border);
  font-size:13px;
}
.account-line:last-child{border:0}
.empty{
  text-align:center;
  padding:25px 10px;
  color:var(--muted);
  font-size:13px;
}
hr{border:0;border-top:1px solid var(--border);margin:15px 0}
a{color:var(--primary)}
@media(min-width:600px){
  body{background:#080e19}
}
</style>
</head>

<body>

<header>
  <div class="header-inner">
    <div class="logo">StoryVerse <span>Easy Download</span></div>
    <div class="small-user" id="headerUser">Guest</div>
  </div>
</header>

<main class="container">

<div id="globalMessage" class="notice hidden"></div>

<!-- AUTHENTICATION -->
<section id="authSection">

  <div class="hero">
    <h2>Welcome to <span>StoryVerse</span></h2>
    <p>Discover movies, music and share your creativity with our community.</p>
  </div>

  <div class="panel">
    <div class="tabs">
      <button class="active" id="loginTab" onclick="showAuth('login')">Login</button>
      <button id="registerTab" onclick="showAuth('register')">Create Account</button>
    </div>

    <form id="loginForm">
      <h2>Login to your account</h2>
      <div class="field">
        <label>Email address</label>
        <input id="loginEmail" type="email" required autocomplete="email">
      </div>
      <div class="field">
        <label>Password</label>
        <input id="loginPassword" type="password" required autocomplete="current-password">
      </div>
      <button class="btn" type="submit">Login</button>
    </form>

    <form id="registerForm" class="hidden">
      <h2>Create your account</h2>
      <div class="field">
        <label>Full name</label>
        <input id="registerName" required maxlength="70">
      </div>
      <div class="field">
        <label>Email address</label>
        <input id="registerEmail" type="email" required autocomplete="email">
      </div>
      <div class="field">
        <label>Password (minimum 6 characters)</label>
        <input id="registerPassword" type="password" minlength="6" required autocomplete="new-password">
      </div>
      <button class="btn" type="submit">Create Account</button>
    </form>

    <p class="muted" id="authMessage" style="margin-top:12px"></p>
  </div>
</section>

<!-- APPLICATION -->
<div id="appSection" class="hidden">

<section id="homePage" class="page">
  <div class="hero">
    <h2>Explore <span>StoryVerse</span></h2>
    <p>Your entertainment and creative community.</p>

    <div class="stats">
      <div class="stat">
        <strong id="welcomeName">User</strong>
        <small>Welcome back</small>
      </div>
      <div class="stat">
        <strong>Free</strong>
        <small>Membership</small>
      </div>
    </div>
  </div>

  <div class="panel">
    <h2>Discover</h2>
    <div class="btn-row">
      <button class="btn" onclick="goPage('moviesPage')">🎬 Movies</button>
      <button class="btn secondary" onclick="goPage('musicPage')">🎵 Music</button>
    </div>
  </div>

  <div class="panel">
    <h2>Join the community</h2>
    <p class="muted">Share your thoughts, pictures and videos with other StoryVerse users.</p>
    <button class="btn" style="margin-top:12px" onclick="goPage('communityPage')">Open Community</button>
  </div>

  <div class="panel">
    <h2>Promote your content</h2>
    <p class="muted">Choose an advertising package to submit a promotion request.</p>
    <button class="btn yellow" style="margin-top:12px" onclick="goPage('advertPage')">View Advertisement Packages</button>
  </div>
</section>

<!-- MOVIES -->
<section id="moviesPage" class="page hidden">
  <div class="panel">
    <h2>🎬 Discover Movies</h2>
    <p class="muted">Search movie listings and view available official listings.</p>
    <div class="field" style="margin-top:12px">
      <input id="movieSearch" placeholder="Search movies...">
    </div>
    <button class="btn" onclick="searchMovies()">Search Movies</button>
    <div class="tabs" style="margin-top:13px">
      <button onclick="movieCategory('Action')">Action</button>
      <button onclick="movieCategory('Comedy')">Comedy</button>
      <button onclick="movieCategory('Drama')">Drama</button>
      <button onclick="movieCategory('Nollywood')">Nollywood</button>
    </div>
  </div>
  <div id="movieResults"></div>
</section>

<!-- MUSIC -->
<section id="musicPage" class="page hidden">
  <div class="panel">
    <h2>🎵 Discover Music</h2>
    <p class="muted">Find music, listen to available previews and visit official listings.</p>
    <div class="field" style="margin-top:12px">
      <input id="musicSearch" placeholder="Search songs or artists...">
    </div>
    <button class="btn" onclick="searchMusic()">Search Music</button>
    <div class="tabs" style="margin-top:13px">
      <button onclick="musicCategory('Afrobeats')">Afrobeats</button>
      <button onclick="musicCategory('Nigerian music')">Nigerian</button>
      <button onclick="musicCategory('Gospel')">Gospel</button>
      <button onclick="musicCategory('Hip Hop')">Hip Hop</button>
    </div>
  </div>
  <div id="musicResults"></div>
</section>

<!-- COMMUNITY -->
<section id="communityPage" class="page hidden">
  <div class="panel">
    <h2>🌍 StoryVerse Community</h2>
    <p class="muted">Share your updates with the community.</p>
    <form id="postForm" style="margin-top:12px">
      <div class="field">
        <label>Your message</label>
        <textarea id="postText" maxlength="3000" placeholder="Write something..."></textarea>
      </div>
      <div class="field">
        <label>Optional picture or video</label>
        <input id="postFile" type="file" accept="image/*,video/*">
      </div>
      <button class="btn">Publish Post</button>
    </form>
  </div>
  <div id="communityPosts"></div>
</section>

<!-- SUBMISSIONS -->
<section id="submitPage" class="page hidden">
  <div class="panel">
    <h2>📤 Submit Your Content</h2>
    <p class="muted">Submit content you own or have permission to share. Submissions require administrator review.</p>

    <form id="submissionForm" style="margin-top:12px">
      <div class="field">
        <label>Content type</label>
        <select id="submissionType" required>
          <option value="Movie">Movie</option>
          <option value="Music">Music</option>
        </select>
      </div>
      <div class="field">
        <label>Title</label>
        <input id="submissionTitle" required maxlength="120">
      </div>
      <div class="field">
        <label>Owner / Artist</label>
        <input id="submissionOwner" required maxlength="120">
      </div>
      <div class="field">
        <label>Description</label>
        <textarea id="submissionDescription" maxlength="1500"></textarea>
      </div>
      <div class="field">
        <label>Content file (maximum 100MB)</label>
        <input id="submissionFile" type="file" required accept="audio/*,video/*">
      </div>
      <div class="field">
        <label>Cover image (optional, maximum 10MB)</label>
        <input id="submissionCover" type="file" accept="image/*">
      </div>
      <div class="field">
        <label>
          <input id="ownershipConfirm" type="checkbox" style="width:auto" required>
          I own this content or have permission to submit it.
        </label>
      </div>
      <button class="btn">Submit for Review</button>
    </form>
  </div>
</section>

<!-- ADVERTISEMENT -->
<section id="advertPage" class="page hidden">
  <div class="panel">
    <h2>📢 Advertisement Packages</h2>
    <p class="muted">Choose a package and submit your promotion request.</p>
    <form id="advertForm" style="margin-top:13px">
      <div class="field">
        <label>Promotion package</label>
        <select id="advertPackage">
          <option value="1000">1 Day — ₦1,000</option>
          <option value="2000">3 Days — ₦2,000</option>
          <option value="5000">7 Days — ₦5,000</option>
          <option value="8000">14 Days — ₦8,000</option>
          <option value="15000">30 Days — ₦15,000</option>
        </select>
      </div>
      <div class="field">
        <label>Advertisement title</label>
        <input id="advertTitle" required maxlength="120">
      </div>
      <div class="field">
        <label>Advertisement description</label>
        <textarea id="advertDescription" required maxlength="1500"></textarea>
      </div>
      <div class="field">
        <label>Website or contact link (optional)</label>
        <input id="advertLink" type="url" placeholder="https://">
      </div>
      <button class="btn">Submit Promotion Request</button>
    </form>
  </div>
</section>

<!-- PAYMENT -->
<section id="paymentPage" class="page hidden">
  <div class="panel">
    <h2>💳 Make Payment</h2>
    <p class="muted">Use the account below to make your transfer. Confirm the beneficiary name shown in OPay before sending money.</p>

    <div class="stat" style="margin-top:14px">
      <small>Bank</small>
      <strong>OPay</strong>
      <hr>
      <small>Account number</small>
      <strong id="opayNumber">6587578800</strong>
      <button class="btn small" style="margin-top:10px" onclick="copyAccount()">Copy Account Number</button>
    </div>

    <div class="notice" style="margin-top:13px">
      Please verify the beneficiary name displayed by OPay before transferring. Do not transfer if the name is incorrect.
    </div>

    <form id="paymentForm" style="margin-top:15px">
      <div class="field">
        <label>Payment purpose</label>
        <select id="paymentPurpose">
          <option>Advertisement</option>
          <option>Sponsored Post</option>
          <option>Featured Music</option>
          <option>Featured Movie</option>
          <option>Premium Membership</option>
        </select>
      </div>
      <div class="field">
        <label>Amount (₦)</label>
        <input id="paymentAmount" type="number" min="1" required placeholder="Enter amount">
      </div>
      <div class="field">
        <label>Transaction reference</label>
        <input id="transactionRef" required maxlength="120">
      </div>
      <div class="field">
        <label>Payment screenshot (maximum 10MB)</label>
        <input id="paymentScreenshot" type="file" accept="image/*" required>
      </div>
      <button class="btn">Submit Payment Proof</button>
    </form>
  </div>

  <div class="panel">
    <h2>Payment History</h2>
    <div id="paymentHistory"><div class="empty">Your payment history will appear here.</div></div>
  </div>
</section>

<!-- ACCOUNT -->
<section id="accountPage" class="page hidden">
  <div class="panel">
    <h2>👤 My Account</h2>
    <div class="account-line"><span>Name</span><strong id="accountName">-</strong></div>
    <div class="account-line"><span>Email</span><strong id="accountEmail">-</strong></div>
    <div class="account-line"><span>Account status</span><strong>Active</strong></div>
    <div class="account-line"><span>Membership</span><strong>Free</strong></div>
    <button class="btn danger" style="margin-top:17px" onclick="logoutUser()">Logout</button>
  </div>
</section>

</div>
</main>

<nav class="bottom-nav hidden" id="bottomNav">
  <button class="active" onclick="goPage('homePage',this)"><span>🏠</span>Home</button>
  <button onclick="goPage('moviesPage',this)"><span>🎬</span>Movies</button>
  <button onclick="goPage('musicPage',this)"><span>🎵</span>Music</button>
  <button onclick="goPage('communityPage',this)"><span>🌍</span>Community</button>
  <button onclick="goPage('accountPage',this)"><span>👤</span>Account</button>
</nav>

<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";

import {
  getAuth,
  createUserWithEmailAndPassword,
  signInWithEmailAndPassword,
  onAuthStateChanged,
  signOut,
  updateProfile
} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";

import {
  getFirestore,
  collection,
  doc,
  setDoc,
  addDoc,
  getDocs,
  query,
  where,
  orderBy,
  limit,
  serverTimestamp
} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

import {
  getStorage,
  ref,
  uploadBytes,
  getDownloadURL
} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-storage.js";

/* YOUR LATEST FIREBASE CONFIGURATION */
const firebaseConfig = {
  apiKey: "AIzaSyCDvThkZnCJdZCFWLGi2t86S7L-61Wo0fU",
  authDomain: "storyverse-easy-download.firebaseapp.com",
  databaseURL: "https://storyverse-easy-download-default-rtdb.firebaseio.com",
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
let currentProfile = null;

const $ = id => document.getElementById(id);

function esc(value){
  return String(value ?? "").replace(/[&<>"']/g, c => ({
    "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
  })[c]);
}

function showMessage(message,error=false){
  const box=$("globalMessage");
  box.textContent=message;
  box.className="notice"+(error?" error":"");
  box.classList.remove("hidden");
  window.scrollTo({top:0,behavior:"smooth"});
  setTimeout(()=>box.classList.add("hidden"),7000);
}

function authMessage(message){
  $("authMessage").textContent=message;
}

function requireLogin(){
  if(!currentUser) throw new Error("Please login first.");
}

function safeUrl(value){
  try{
    const u=new URL(value);
    return ["http:","https:"].includes(u.protocol)?u.href:"#";
  }catch{return "#";}
}

function fileLimit(file,maxMB,types){
  if(!file) throw new Error("Please select a file.");
  if(file.size>maxMB*1024*1024) throw new Error("File must not exceed "+maxMB+"MB.");
  if(!types.some(t=>file.type.startsWith(t))) throw new Error("Unsupported file type.");
}

async function uploadFile(path,file){
  const storageRef=ref(storage,path);
  await uploadBytes(storageRef,file,{contentType:file.type});
  return await getDownloadURL(storageRef);
}

window.showAuth=function(type){
  $("loginForm").classList.toggle("hidden",type!=="login");
  $("registerForm").classList.toggle("hidden",type!=="register");
  $("loginTab").classList.toggle("active",type==="login");
  $("registerTab").classList.toggle("active",type==="register");
  authMessage("");
};

window.goPage=function(id,button){
  document.querySelectorAll(".page").forEach(p=>p.classList.add("hidden"));
  $(id).classList.remove("hidden");
  document.querySelectorAll(".bottom-nav button").forEach(b=>b.classList.remove("active"));
  if(button)button.classList.add("active");
  else{
    const map={homePage:0,moviesPage:1,musicPage:2,communityPage:3,accountPage:4};
    const buttons=document.querySelectorAll(".bottom-nav button");
    if(map[id]!==undefined)buttons[map[id]].classList.add("active");
  }
  if(id==="communityPage")loadPosts();
  if(id==="paymentPage")loadPaymentHistory();
};

$("registerForm").addEventListener("submit",async e=>{
  e.preventDefault();
  try{
    authMessage("Creating your account...");
    const name=$("registerName").value.trim();
    const email=$("registerEmail").value.trim();
    const password=$("registerPassword").value;
    const credential=await createUserWithEmailAndPassword(auth,email,password);
    await updateProfile(credential.user,{displayName:name});
    await setDoc(doc(db,"users",credential.user.uid),{
      uid:credential.user.uid,
      name,
      email,
      createdAt:serverTimestamp(),
      status:"active"
    });
    authMessage("Account created successfully.");
  }catch(err){
    authMessage("Registration error: "+err.code+" — "+err.message);
  }
});

$("loginForm").addEventListener("submit",async e=>{
  e.preventDefault();
  try{
    authMessage("Signing in...");
    await signInWithEmailAndPassword(
      auth,
      $("loginEmail").value.trim(),
      $("loginPassword").value
    );
    authMessage("Login successful.");
  }catch(err){
    authMessage("Login error: "+err.code+" — "+err.message);
  }
});

window.logoutUser=async function(){
  try{
    await signOut(auth);
    showMessage("You have logged out.");
  }catch(e){showMessage(e.message,true);}
};

onAuthStateChanged(auth,async user=>{
  currentUser=user;
  if(user){
    $("authSection").classList.add("hidden");
    $("appSection").classList.remove("hidden");
    $("bottomNav").classList.remove("hidden");
    $("headerUser").textContent=user.displayName||user.email;
    $("welcomeName").textContent=user.displayName||"User";
    $("accountName").textContent=user.displayName||"Not set";
    $("accountEmail").textContent=user.email||"-";
    try{
      const snap=await getDocs(query(
        collection(db,"users"),
        where("uid","==",user.uid),
        limit(1)
      ));
      currentProfile=snap.empty?null:snap.docs[0].data();
    }catch(e){console.warn("Profile read:",e);}
    loadPosts();
    loadPaymentHistory();
  }else{
    currentProfile=null;
    $("authSection").classList.remove("hidden");
    $("appSection").classList.add("hidden");
    $("bottomNav").classList.add("hidden");
    $("headerUser").textContent="Guest";
  }
});

/* MOVIE SEARCH */
async function itunesSearch(term,media){
  const url="https://itunes.apple.com/search?term="+encodeURIComponent(term)+
    "&media="+media+"&entity="+(media==="movie"?"movie":"song")+
    "&country=ng&limit=20";
  const response=await fetch(url);
  if(!response.ok)throw new Error("Search service unavailable.");
  return await response.json();
}

function renderMovies(items){
  const box=$("movieResults");
  if(!items.length){box.innerHTML='<div class="empty">No movies found. Try another search.</div>';return;}
  box.innerHTML=items.map(item=>`
    <div class="media-card">
      <img src="${esc(item.artworkUrl100||"")}" alt="Movie poster" loading="lazy">
      <div class="media-info">
        <h3>${esc(item.trackName)}</h3>
        <p>${esc(item.primaryGenreName||"Movie")}</p>
        <p>${esc(item.longDescription||item.shortDescription||"View the official listing for details.")}</p>
        <a href="${esc(safeUrl(item.trackViewUrl))}" target="_blank" rel="noopener">View official listing ↗</a>
      </div>
    </div>
  `).join("");
}

window.searchMovies=async function(){
  const term=$("movieSearch").value.trim();
  if(!term){showMessage("Enter a movie name.",true);return;}
  $("movieResults").innerHTML='<div class="empty">Searching movies...</div>';
  try{
    let data=await itunesSearch(term,"movie");
    if(!data.results?.length){
      const response=await fetch("https://itunes.apple.com/search?term="+encodeURIComponent(term)+"&media=movie&entity=movie&country=us&limit=20");
      data=await response.json();
    }
    renderMovies(data.results||[]);
  }catch(e){
    $("movieResults").innerHTML='<div class="empty">Could not load movies. Please try again.</div>';
  }
};

window.movieCategory=async function(category){
  $("movieSearch").value=category;
  await searchMovies();
};

/* MUSIC SEARCH */
function renderMusic(items){
  const box=$("musicResults");
  if(!items.length){box.innerHTML='<div class="empty">No music found. Try another search.</div>';return;}
  box.innerHTML=items.map(item=>`
    <div class="media-card">
      <img src="${esc(item.artworkUrl100||"")}" alt="Music artwork" loading="lazy">
      <div class="media-info">
        <h3>${esc(item.trackName)}</h3>
        <p>${esc(item.artistName||"Unknown artist")}</p>
        <p>${esc(item.collectionName||"Music")}</p>
        ${item.previewUrl?`<audio controls preload="none" src="${esc(safeUrl(item.previewUrl))}"></audio>`:""}
        <a href="${esc(safeUrl(item.trackViewUrl))}" target="_blank" rel="noopener">View official listing ↗</a>
      </div>
    </div>
  `).join("");
}

window.searchMusic=async function(){
  const term=$("musicSearch").value.trim();
  if(!term){showMessage("Enter a song or artist.",true);return;}
  $("musicResults").innerHTML='<div class="empty">Searching music...</div>';
  try{
    let data=await itunesSearch(term,"music");
    if(!data.results?.length){
      const response=await fetch("https://itunes.apple.com/search?term="+encodeURIComponent(term)+"&media=music&entity=song&country=us&limit=20");
      data=await response.json();
    }
    renderMusic(data.results||[]);
  }catch(e){
    $("musicResults").innerHTML='<div class="empty">Could not load music. Please try again.</div>';
  }
};

window.musicCategory=async function(category){
  $("musicSearch").value=category;
  await searchMusic();
};

/* COMMUNITY POSTS */
$("postForm").addEventListener("submit",async e=>{
  e.preventDefault();
  try{
    requireLogin();
    const message=$("postText").value.trim();
    const file=$("postFile").files[0];
    if(!message&&!file)throw new Error("Write a message or select a picture/video.");
    let fileUrl="",fileType="";
    if(file){
      fileLimit(file,100,["image/","video/"]);
      fileUrl=await uploadFile(
        "posts/"+currentUser.uid+"/"+Date.now()+"_"+file.name.replace(/[^a-zA-Z0-9._-]/g,"_"),
        file
      );
      fileType=file.type.startsWith("video/")?"video":"image";
    }
    await addDoc(collection(db,"posts"),{
      uid:currentUser.uid,
      author:currentUser.displayName||currentUser.email,
      text:message,
      fileUrl,
      fileType,
      status:"published",
      createdAt:serverTimestamp()
    });
    $("postText").value="";
    $("postFile").value="";
    showMessage("Your post has been published.");
    await loadPosts();
  }catch(err){showMessage(err.message,true);}
});

async function loadPosts(){
  if(!currentUser)return;
  const box=$("communityPosts");
  box.innerHTML='<div class="empty">Loading community posts...</div>';
  try{
    const snap=await getDocs(query(
      collection(db,"posts"),
      where("status","==","published"),
      orderBy("createdAt","desc"),
      limit(40)
    ));
    if(snap.empty){
      box.innerHTML='<div class="empty">No community posts yet. Be the first to post!</div>';
      return;
    }
    box.innerHTML=snap.docs.map(d=>{
      const p=d.data();
      let media="";
      if(p.fileUrl&&p.fileType==="image"){
        media=`<img src="${esc(p.fileUrl)}" alt="Community post image" loading="lazy">`;
      }
      if(p.fileUrl&&p.fileType==="video"){
        media=`<video src="${esc(p.fileUrl)}" controls playsinline preload="metadata"></video>`;
      }
      const date=p.createdAt?.toDate?p.createdAt.toDate().toLocaleString():"Recently";
      return `
        <div class="post">
          <div class="post-meta">${esc(p.author||"StoryVerse user")} · ${esc(date)}</div>
          <p>${esc(p.text||"").replace(/\n/g,"<br>")}</p>
          ${media}
        </div>`;
    }).join("");
  }catch(e){
    box.innerHTML='<div class="empty">Could not load posts: '+esc(e.message)+'</div>';
  }
}

/* CONTENT SUBMISSIONS */
$("submissionForm").addEventListener("submit",async e=>{
  e.preventDefault();
  try{
    requireLogin();
    const file=$("submissionFile").files[0];
    const cover=$("submissionCover").files[0];
    fileLimit(file,100,["audio/","video/"]);
    if(cover)fileLimit(cover,10,["image/"]);
    if(!$("ownershipConfirm").checked)throw new Error("Please confirm that you own the content or have permission.");
    const id=Date.now()+"_"+Math.random().toString(36).slice(2);
    const fileUrl=await uploadFile(
      "submissions/"+currentUser.uid+"/"+id+"_"+file.name.replace(/[^a-zA-Z0-9._-]/g,"_"),
      file
    );
    let coverUrl="";
    if(cover){
      coverUrl=await uploadFile(
        "submission-covers/"+currentUser.uid+"/"+id+"_"+cover.name.replace(/[^a-zA-Z0-9._-]/g,"_"),
        cover
      );
    }
    await addDoc(collection(db,"submissions"),{
      uid:currentUser.uid,
      type:$("submissionType").value,
      title:$("submissionTitle").value.trim(),
      owner:$("submissionOwner").value.trim(),
      description:$("submissionDescription").value.trim(),
      fileUrl,
      fileType:file.type,
      coverUrl,
      status:"pending",
      createdAt:serverTimestamp()
    });
    $("submissionForm").reset();
    showMessage("Your content has been submitted for administrator review.");
  }catch(err){showMessage(err.message,true);}
});

/* ADVERTISEMENT REQUEST */
$("advertForm").addEventListener("submit",async e=>{
  e.preventDefault();
  try{
    requireLogin();
    const amount=Number($("advertPackage").value);
    const link=$("advertLink").value.trim();
    if(link&&safeUrl(link)==="#")throw new Error("Enter a valid website link.");
    await addDoc(collection(db,"advertisements"),{
      uid:currentUser.uid,
      email:currentUser.email,
      packageAmount:amount,
      title:$("advertTitle").value.trim(),
      description:$("advertDescription").value.trim(),
      link,
      status:"pending",
      paymentStatus:"unpaid",
      createdAt:serverTimestamp()
    });
    $("advertForm").reset();
    showMessage("Your advertisement request has been submitted. Please make payment and submit proof.");
    goPage("paymentPage");
    $("paymentPurpose").value="Advertisement";
    $("paymentAmount").value=amount;
  }catch(err){showMessage(err.message,true);}
});

/* OPay */
window.copyAccount=async function(){
  try{
    await navigator.clipboard.writeText("6587578800");
    showMessage("OPay account number copied.");
  }catch(e){
    showMessage("Account number: 6587578800");
  }
};

/* PAYMENT PROOF */
$("paymentForm").addEventListener("submit",async e=>{
  e.preventDefault();
  try{
    requireLogin();
    const amount=Number($("paymentAmount").value);
    const file=$("paymentScreenshot").files[0];
    if(!Number.isFinite(amount)||amount<=0)throw new Error("Enter a valid payment amount.");
    fileLimit(file,10,["image/"]);
    const path="payment-proofs/"+currentUser.uid+"/"+Date.now()+"_"+file.name.replace(/[^a-zA-Z0-9._-]/g,"_");
    const proofUrl=await uploadFile(path,file);
    await addDoc(collection(db,"payments"),{
      uid:currentUser.uid,
      email:currentUser.email,
      purpose:$("paymentPurpose").value,
      amount,
      transactionRef:$("transactionRef").value.trim(),
      proofUrl,
      status:"pending",
      createdAt:serverTimestamp()
    });
    $("paymentForm").reset();
    showMessage("Payment proof submitted. Your payment is awaiting administrator verification.");
    await loadPaymentHistory();
  }catch(err){showMessage(err.message,true);}
});

/* PAYMENT HISTORY */
async function loadPaymentHistory(){
  if(!currentUser)return;
  const box=$("paymentHistory");
  box.innerHTML='<div class="empty">Loading payment history...</div>';
  try{
    const snap=await getDocs(query(
      collection(db,"payments"),
      where("uid","==",currentUser.uid),
      limit(50)
    ));
    if(snap.empty){
      box.innerHTML='<div class="empty">You have not submitted any payment proof yet.</div>';
      return;
    }
    const items=snap.docs.map(d=>({id:d.id,...d.data()}));
    items.sort((a,b)=>{
      const ta=a.createdAt?.toMillis?a.createdAt.toMillis():0;
      const tb=b.createdAt?.toMillis?b.createdAt.toMillis():0;
      return tb-ta;
    });
    box.innerHTML=items.map(p=>{
      const date=p.createdAt?.toDate?p.createdAt.toDate().toLocaleString():"Recently";
      return `
        <div class="post">
          <h3>${esc(p.purpose||"Payment")}</h3>
          <p>Amount: <strong>₦${Number(p.amount||0).toLocaleString("en-NG")}</strong></p>
          <p class="muted">Reference: ${esc(p.transactionRef||"-")}</p>
          <p class="muted">Date: ${esc(date)}</p>
          <span class="badge">${esc(p.status||"pending")}</span>
          ${p.proofUrl?`<p><a href="${esc(p.proofUrl)}" target="_blank" rel="noopener">View submitted proof</a></p>`:""}
        </div>`;
    }).join("");
  }catch(e){
    box.innerHTML='<div class="empty">Could not load payment history: '+esc(e.message)+'</div>';
  }
}

/* START PAGE */
$("movieResults").innerHTML='<div class="empty">Search for a movie to get started.</div>';
$("musicResults").innerHTML='<div class="empty">Search for music to get started.</div>';
</script>

</body>
</html>
