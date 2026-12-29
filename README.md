
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>OMEX AI PRO 2.0</title>
<style>
:root{
 --bg:#080d19;--panel:#111b2e;--panel2:#192943;
 --text:#f4f7ff;--muted:#a7b7d0;--blue:#438cff;
 --border:#2a3d5d;--green:#57e6a0;
}
*{box-sizing:border-box}
body{
 margin:0;background:var(--bg);color:var(--text);
 font-family:Arial,sans-serif;min-height:100vh;
}
button,input,textarea,select{font:inherit}
button{
 background:var(--blue);color:white;border:0;border-radius:9px;
 padding:11px 15px;cursor:pointer;font-weight:bold;
}
button:hover{filter:brightness(1.15)}
button.secondary{background:#263b5c}
button.danger{background:#a9364c}
input,textarea,select{
 background:#0c1729;color:white;border:1px solid var(--border);
 border-radius:9px;padding:12px;width:100%;
}
textarea{min-height:110px;resize:vertical}
header{
 display:flex;justify-content:space-between;align-items:center;
 padding:16px 20px;background:#101a2d;
 border-bottom:1px solid var(--border);gap:10px;
}
.logo{font-size:21px;font-weight:900;color:#79adff}
.status{font-size:12px;color:var(--green)}
.layout{display:flex;min-height:calc(100vh - 60px)}
nav{
 width:225px;flex-shrink:0;background:#0e182a;
 padding:15px;display:flex;flex-direction:column;gap:8px;
 border-right:1px solid var(--border);
}
nav button{text-align:left;background:#192943}
nav button.active{background:#3478e5}
nav .navtitle{font-size:11px;color:var(--muted);margin:15px 5px 3px}
main{flex:1;min-width:0;padding:22px}
.page{display:none}
.page.active{display:block}
h1{font-size:25px;margin-top:0}
h2{font-size:19px}
p{line-height:1.5;color:#d2def0}
.muted{color:var(--muted);font-size:13px}
.card{
 background:var(--panel);border:1px solid var(--border);
 border-radius:13px;padding:17px;margin-bottom:15px;
}
.row{display:flex;gap:9px;align-items:center}
.row>*{min-width:0}
.row input{flex:1}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:12px}
.stat{font-size:25px;font-weight:bold;color:#83b5ff}
#chatbox{
 height:min(58vh,600px);overflow-y:auto;display:flex;
 flex-direction:column;gap:12px;padding:12px;
 background:#0b1424;border-radius:12px;border:1px solid var(--border);
}
.message{
 max-width:88%;padding:13px 15px;border-radius:13px;
 white-space:pre-wrap;overflow-wrap:anywhere;line-height:1.5;
}
.message.ai{background:#1b2b46;align-self:flex-start}
.message.user{background:#285da6;align-self:flex-end}
.message .who{font-size:11px;color:#a9caff;margin-bottom:5px}
.chattools{display:flex;gap:8px;margin-top:10px}
.chattools input{flex:1}
pre{
 background:#081321;border:1px solid var(--border);padding:14px;
 border-radius:10px;white-space:pre-wrap;overflow-wrap:anywhere;
 max-height:420px;overflow:auto;color:#c7e1ff;
}
canvas{
 display:block;width:100%;max-width:650px;height:auto;
 background:#101a2b;border:1px solid var(--border);
 border-radius:10px;margin:10px 0;
}
img.preview{max-width:100%;max-height:350px;display:block;margin-top:12px;border-radius:10px}
label{display:block;margin:12px 0 6px;color:#c6d7ee}
.spacer{height:10px}
footer{color:#8294ae;font-size:12px;text-align:center;padding:20px}
@media(max-width:700px){
 .layout{flex-direction:column}
 nav{width:100%;flex-direction:row;overflow-x:auto}
 nav button{white-space:nowrap;font-size:12px;padding:10px}
 nav .navtitle{display:none}
 main{padding:13px}
 header{padding:12px}
 .logo{font-size:17px}
}
</style>
</head>
<body>

<header>
 <div class="logo">⚡ OMEX AI PRO 2.0</div>
 <div class="status" id="status">● OFFLINE MODE</div>
</header>

<div class="layout">
<nav>
 <div class="navtitle">OMEX TOOLS</div>
 <button class="active" data-page="chat">💬 AI Chat</button>
 <button data-page="math">🧮 Math Lab</button>
 <button data-page="code">💻 Code Lab</button>
 <button data-page="maker">🌐 HTML Maker</button>
 <button data-page="images">🎨 Image Studio</button>
 <button data-page="files">📁 File Reader</button>
 <button data-page="memory">🧠 Memory</button>
 <button data-page="voice">🎤 Voice</button>
 <button data-page="search">🔎 Local Search</button>
 <button data-page="about">ℹ️ About</button>
</nav>

<main>

<!-- CHAT -->
<section id="chat" class="page active">
 <h1>💬 OMEX AI PRO</h1>
 <p>Your offline assistant. Ask questions, do math, or get coding help.</p>
 <div id="chatbox"></div>
 <div class="chattools">
  <input id="question" placeholder="Ask OMEX anything..."
   onkeydown="if(event.key==='Enter')sendMessage()">
  <button onclick="sendMessage()">Send ➤</button>
 </div>
 <div class="row" style="margin-top:9px;flex-wrap:wrap">
  <button class="secondary" onclick="startVoice()">🎤 Speak</button>
  <button class="secondary" onclick="speakLast()">🔊 Read answer</button>
  <button class="secondary" onclick="newChat()">New chat</button>
 </div>
 <p class="muted">Your conversations are saved in this browser.</p>
</section>

<!-- MATH -->
<section id="math" class="page">
 <h1>🧮 Math Lab</h1>
 <div class="card">
  <p>Calculate using +, -, *, /, ^, parentheses, and functions.</p>
  <input id="mathInput" placeholder="Example: (90^11) / 200">
  <div class="spacer"></div>
  <button onclick="calculate()">Calculate</button>
  <h2>Answer</h2>
  <pre id="mathResult">Your answer appears here.</pre>
  <p class="muted">Functions: sqrt(), sin(), cos(), tan(), abs(), log(), ln(), factorial(). Constants: pi, e.</p>
 </div>
 <div class="card">
  <h2>Quick calculations</h2>
  <div class="grid">
   <button class="secondary" onclick="quickMath('2^100')">2 to the power of 100</button>
   <button class="secondary" onclick="quickMath('sqrt(144)')">Square root of 144</button>
   <button class="secondary" onclick="quickMath('pi*10')">Pi times 10</button>
   <button class="secondary" onclick="quickMath('factorial(10)')">10 factorial</button>
  </div>
 </div>
</section>

<!-- CODE LAB -->
<section id="code" class="page">
 <h1>💻 Code Lab</h1>
 <p>Get starter code for websites, JavaScript, and Roblox Lua.</p>
 <label>Choose a code type</label>
 <select id="codeType">
  <option value="html">HTML Website</option>
  <option value="game">Simple JavaScript Game</option>
  <option value="lua">Roblox Lua Script</option>
  <option value="part">Roblox Create a Part</option>
  <option value="leader">Roblox Leaderstats</option>
  <option value="speed">Roblox Speed Boost</option>
 </select>
 <label>What should it do?</label>
 <textarea id="codePrompt" placeholder="Example: Make a car racing game"></textarea>
 <button onclick="makeCode()">Create Code</button>
 <pre id="codeOutput">Your code will appear here.</pre>
 <button onclick="downloadCode()">Download Code</button>
 <button class="secondary" onclick="copyCode()">Copy Code</button>
 <p class="muted">Roblox scripts need to be placed in the correct Script or LocalScript location in Roblox Studio.</p>
</section>

<!-- HTML MAKER -->
<section id="maker" class="page">
 <h1>🌐 HTML Maker</h1>
 <div class="card">
  <label>Website title</label>
  <input id="siteTitle" value="My Awesome Website">
  <label>Website description</label>
  <textarea id="siteDescription" placeholder="Describe your website"></textarea>
  <label>Choose a color</label>
  <input type="color" id="siteColor" value="#3478e5">
  <button onclick="makeWebsite()">Build Website</button>
 </div>
 <pre id="htmlOutput">Your HTML will appear here.</pre>
 <div class="row" style="flex-wrap:wrap">
  <button onclick="downloadWebsite()">Download Website</button>
  <button class="secondary" onclick="previewWebsite()">Preview Website</button>
 </div>
 <iframe id="websitePreview" title="Website preview"
  style="width:100%;height:300px;background:white;border:0;border-radius:10px;margin-top:12px"></iframe>
</section>

<!-- IMAGE STUDIO -->
<section id="images" class="page">
 <h1>🎨 Image Studio</h1>
 <p>Create colorful artwork with your own words. This uses local drawing effects, not a real AI image model.</p>
 <div class="card">
  <label>Describe your picture</label>
  <input id="imagePrompt" placeholder="Example: blue galaxy with stars">
  <label>Choose a color</label>
  <input type="color" id="imageColor" value="#397cff">
  <button onclick="createPicture()">Create Picture</button>
  <canvas id="art" width="900" height="520"></canvas>
  <button onclick="downloadPicture()">Download Picture</button>
 </div>
 <div class="card">
  <h2>Open a picture</h2>
  <input type="file" id="imageFile" accept="image/*">
  <img id="imagePreview" class="preview" alt="Uploaded picture preview">
  <p class="muted">OMEX can display your image here, but offline it cannot interpret what the picture contains.</p>
 </div>
</section>

<!-- FILES -->
<section id="files" class="page">
 <h1>📁 File Reader</h1>
 <div class="card">
  <p>Open a text or code file from your computer.</p>
  <input type="file" id="fileInput">
  <pre id="fileOutput">Choose a file to read it.</pre>
  <button class="secondary" onclick="copyText('fileOutput')">Copy file text</button>
 </div>
</section>

<!-- MEMORY -->
<section id="memory" class="page">
 <h1>🧠 OMEX Memory</h1>
 <div class="card">
  <h2>Saved facts</h2>
  <p class="muted">These are saved only in this browser using local storage.</p>
  <div class="row">
   <input id="memoryInput" placeholder="Example: My favorite game is Roblox">
   <button onclick="saveMemory()">Save</button>
  </div>
  <div id="memoryList"></div>
 </div>
 <div class="card">
  <h2>Conversation history</h2>
  <p id="historyInfo">Loading history...</p>
  <button class="danger" onclick="clearHistory()">Delete conversation history</button>
  <button class="danger" onclick="clearMemory()">Delete saved facts</button>
 </div>
</section>

<!-- VOICE -->
<section id="voice" class="page">
 <h1>🎤 Voice Center</h1>
 <div class="card">
  <h2>Speak to OMEX</h2>
  <p>Use your microphone to talk to the assistant if your browser supports speech recognition.</p>
  <button onclick="startVoice()">🎤 Start Listening</button>
  <pre id="voiceResult">Your speech will appear here.</pre>
  <h2>Spoken answers</h2>
  <button onclick="speakLast()">🔊 Speak last answer</button>
  <button class="secondary" onclick="stopSpeaking()">Stop speaking</button>
  <p class="muted">Voice features depend on your browser and may require microphone permission.</p>
 </div>
</section>

<!-- LOCAL SEARCH -->
<section id="search" class="page">
 <h1>🔎 Local Search</h1>
 <p>Search OMEX's built-in knowledge. This is not a live internet search.</p>
 <div class="row">
  <input id="searchInput" placeholder="Search Roblox, math, science..."
   onkeydown="if(event.key==='Enter')localSearch()">
  <button onclick="localSearch()">Search</button>
 </div>
 <div id="searchResults" class="card" style="margin-top:15px">Search results will appear here.</div>
</section>

<!-- ABOUT -->
<section id="about" class="page">
 <h1>ℹ️ About OMEX AI PRO 2.0</h1>
 <div class="grid">
  <div class="card"><div class="stat">OFFLINE</div><p>No API key needed.</p></div>
  <div class="card"><div class="stat">10+</div><p>Built-in tools and features.</p></div>
  <div class="card"><div class="stat">LOCAL</div><p>Memory stored in your browser.</p></div>
 </div>
 <div class="card">
  <h2>What OMEX can do</h2>
  <p>✓ Answer built-in questions</p>
  <p>✓ Solve many math expressions</p>
  <p>✓ Generate starter code</p>
  <p>✓ Build simple HTML pages</p>
  <p>✓ Make procedural artwork</p>
  <p>✓ Read uploaded text files</p>
  <p>✓ Save facts and conversations</p>
  <p>✓ Use browser voice features</p>
  <h2>What still needs online AI</h2>
  <p>✗ Live internet search and current news</p>
  <p>✗ True AI image generation</p>
  <p>✗ Real image understanding</p>
  <p>✗ Unlimited general knowledge</p>
  <p>✗ ChatGPT-level reasoning</p>
 </div>
</section>

<footer>OMEX AI PRO 2.0 • Built for offline use</footer>
</main>
</div>

<script>
"use strict";

/* NAVIGATION */
document.querySelectorAll("nav button[data-page]").forEach(button=>{
 button.addEventListener("click",()=>{
  document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
  document.querySelectorAll("nav button").forEach(b=>b.classList.remove("active"));
  document.getElementById(button.dataset.page).classList.add("active");
  button.classList.add("active");
  if(button.dataset.page==="memory")refreshMemory();
 });
});

/* STORAGE */
function getStored(key,fallback){
 try{
  const v=localStorage.getItem(key);
  return v===null?fallback:JSON.parse(v);
 }catch{return fallback;}
}
function store(key,value){
 try{localStorage.setItem(key,JSON.stringify(value));}
 catch{setStatus("Storage full or unavailable");}
}
let messages=getStored("omex20_messages",[]);
let memories=getStored("omex20_memories",[]);
let lastAnswer="";

function setStatus(text){
 document.getElementById("status").textContent="● "+text;
}

/* CHAT */
function addMessage(text,who,save=true){
 const box=document.getElementById("chatbox");
 const d=document.createElement("div");
 d.className="message "+who;
 const name=document.createElement("div");
 name.className="who";
 name.textContent=who==="ai"?"OMEX AI PRO":"YOU";
 const content=document.createElement("div");
 content.textContent=text;
 d.append(name,content);
 box.appendChild(d);
 box.scrollTop=box.scrollHeight;
 if(save){
  messages.push({text,who});
  messages=messages.slice(-150);
  store("omex20_messages",messages);
 }
 if(who==="ai")lastAnswer=text;
}
function renderMessages(){
 const box=document.getElementById("chatbox");
 box.innerHTML="";
 if(!messages.length){
  addMessage("Hello! I'm OMEX AI PRO 2.0! ⚡\nAsk me a question or try one of my tools.","ai");
  return;
 }
 messages.forEach(m=>addMessage(m.text,m.who,false));
}
function newChat(){
 if(!confirm("Start a new chat? Your saved facts will stay."))return;
 messages=[];
 store("omex20_messages",messages);
 renderMessages();
}
function clearHistory(){
 if(!confirm("Delete all saved conversation history?"))return;
 messages=[];
 store("omex20_messages",messages);
 renderMessages();
 document.getElementById("historyInfo").textContent="Conversation history deleted.";
}
function sendMessage(){
 const input=document.getElementById("question");
 const q=input.value.trim();
 if(!q)return;
 input.value="";
 addMessage(q,"user");
 setStatus("THINKING");
 setTimeout(()=>{
  const a=answerQuestion(q);
  addMessage(a,"ai");
  setStatus("OFFLINE MODE");
 },120);
}

/* MATH PARSER */
function evaluateMath(source){
 const tokens=source.match(/(?:\d+(?:\.\d*)?|\.\d+)(?:e[+-]?\d+)?|[a-zA-Z]+|[()+\-*/^!,]/gi);
 if(!tokens||tokens.join("").toLowerCase()!==source.replace(/\s+/g,"").toLowerCase()){
  throw Error("I couldn't understand that math expression.");
 }
 let t=tokens.map(x=>x.toLowerCase());
 let i=0;
 const constants={pi:Math.PI,e:Math.E};
 const funcs={
  sqrt:Math.sqrt,sin:x=>Math.sin(x*Math.PI/180),
  cos:x=>Math.cos(x*Math.PI/180),tan:x=>Math.tan(x*Math.PI/180),
  abs:Math.abs,log:Math.log10,ln:Math.log,
  floor:Math.floor,ceil:Math.ceil,round:Math.round,
  asin:x=>Math.asin(x)*180/Math.PI,
  acos:x=>Math.acos(x)*180/Math.PI,
  atan:x=>Math.atan(x)*180/Math.PI
 };
 function peek(){return t[i];}
 function take(){return t[i++];}
 function expression(){return addSub();}
 function addSub(){
  let v=mulDiv();
  while(peek()==="+"||peek()==="-"){
   const op=take(),b=mulDiv();
   v=op==="+"?v+b:v-b;
  }
  return v;
 }
 function mulDiv(){
  let v=unary();
  while(peek()==="*"||peek()==="/"){
   const op=take(),b=unary();
   if(op==="/"&&b===0)throw Error("Cannot divide by zero.");
   v=op==="*"?v*b:v/b;
  }
  return v;
 }
 function unary(){
  if(peek()==="+"){take();return unary();}
  if(peek()==="-"){take();return -unary();}
  return power();
 }
 function power(){
  let v=postfix();
  if(peek()==="^"){
   take();v=Math.pow(v,unary());
  }
  return v;
 }
 function postfix(){
  let v=primary();
  while(peek()==="!"){
   take();
   if(v<0||v>170||!Number.isInteger(v))throw Error("Factorial needs a whole number from 0 to 170.");
   let r=1;for(let n=2;n<=v;n++)r*=n;
   v=r;
  }
  return v;
 }
 function primary(){
  const x=take();
  if(x===undefined)throw Error("Expression is incomplete.");
  if(x==="("){
   const v=expression();
   if(take()!==")")throw Error("Missing closing parenthesis.");
   return v;
  }
  if(/^\d|^\./.test(x))return Number(x);
  if(constants[x]!==undefined)return constants[x];
  if(funcs[x]){
   if(take()!=="(")throw Error(x+" needs parentheses.");
   const v=expression();
   if(take()!==")")throw Error("Missing closing parenthesis.");
   return funcs[x](v);
  }
  if(x==="factorial"){
   if(take()!=="(")throw Error("Use factorial(number).");
   const v=expression();
   if(take()!==")")throw Error("Missing closing parenthesis.");
   if(v<0||v>170||!Number.isInteger(v))throw Error("Factorial needs a whole number from 0 to 170.");
   let r=1;for(let n=2;n<=v;n++)r*=n;return r;
  }
  throw Error("Unknown number or function: "+x);
 }
 const result=expression();
 if(i<t.length)throw Error("Unexpected symbol: "+peek());
 if(!Number.isFinite(result))throw Error("The answer is too large or not a real number.");
 return result;
}
function calculate(){
 try{
  const input=document.getElementById("mathInput").value;
  const result=evaluateMath(input);
  document.getElementById("mathResult").textContent=
   result.toLocaleString("en-US",{maximumFractionDigits:12})+
   "\n\nExact JavaScript result: "+result;
 }catch(e){document.getElementById("mathResult").textContent="Math error: "+e.message;}
}
function quickMath(s){
 document.getElementById("mathInput").value=s;
 calculate();
}

/* BUILT-IN KNOWLEDGE */
const knowledge=[
 {keys:["roblox","lua","roblox studio"],title:"Roblox",text:"Roblox games are created in Roblox Studio. Roblox scripts use Luau, a language based on Lua. Common script types are Script, LocalScript, and ModuleScript."},
 {keys:["leaderstats","leaderboard"],title:"Roblox leaderstats",text:"Leaderstats display player statistics. You can create a folder named leaderstats under each Player and add values such as IntValue for Coins or Wins."},
 {keys:["science","gravity"],title:"Gravity",text:"Gravity is an attractive force between objects with mass. On Earth, gravity makes objects accelerate downward at about 9.8 metres per second squared."},
 {keys:["planet","solar system"],title:"Solar system",text:"Our solar system has eight recognized planets: Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus, and Neptune."},
 {keys:["history","ancient egypt"],title:"History",text:"History is the study of past events and people. Ancient Egypt is known for its pyramids, pharaohs, hieroglyphs, and the Nile River."},
 {keys:["html","website"],title:"HTML",text:"HTML is the language used to structure web pages. CSS controls appearance, and JavaScript adds interactive behaviour."},
 {keys:["javascript","js"],title:"JavaScript",text:"JavaScript is a programming language commonly used to make websites interactive. It can also run outside browsers with environments such as Node.js."},
 {keys:["slime"],title:"Slime recipe",text:"A common slime recipe uses school glue, a little baking soda, and contact lens solution containing boric acid or sodium borate. Add the solution slowly. Ask an adult for help, never eat slime, and wash your hands."},
 {keys:["capital of france"],title:"France",text:"The capital of France is Paris."},
 {keys:["capital of usa","capital of america"],title:"United States",text:"The capital of the United States is Washington, D.C."},
 {keys:["largest planet"],title:"Jupiter",text:"Jupiter is the largest planet in our solar system."},
 {keys:["water formula"],title:"Water",text:"The chemical formula for water is H₂O: each water molecule contains two hydrogen atoms and one oxygen atom."},
 {keys:["photosynthesis"],title:"Photosynthesis",text:"Photosynthesis is how plants use light energy to turn water and carbon dioxide into sugars, releasing oxygen."},
 {keys:["dinosaur"],title:"Dinosaurs",text:"Dinosaurs were a diverse group of reptiles that lived millions of years ago. Birds are the living descendants of theropod dinosaurs."},
 {keys:["youtube"],title:"YouTube",text:"YouTube is a video-sharing platform where creators publish videos, livestreams, and other content. I don't have live information about creators."}
];

function answerQuestion(q){
 const lower=q.toLowerCase().trim();
 const mathWords=lower.match(/(?:what is |calculate |solve )?[-\d(][\d\s()+\-*/^!.]*\d/);
 if(mathWords){
  try{
   const cleaned=lower.replace(/^(what is|calculate|solve)\s+/,"").replace(/power of/g,"^");
   if(/^[\d\s()+\-*/^!.]+$/.test(cleaned)){
    return "The answer is: "+evaluateMath(cleaned);
   }
  }catch{}
 }
 if(/\b(hi|hello|hey|helo|hellow)\b/.test(lower))return "Hello! ⚡ I'm OMEX AI PRO 2.0. What should we work on?";
 if(lower.includes("your name"))return "My name is OMEX AI PRO 2.0!";
 if(lower.includes("who made you"))return "I'm OMEX AI PRO, a browser-based offline assistant.";
 if(lower.includes("what can you do"))return "I can help with built-in knowledge, math, Roblox code examples, HTML, files, artwork, and browser voice features. Try the tools on the left!";
 if(lower.includes("latest news")||lower.includes("today's news"))return "I cannot access live news in offline mode. I can only answer using built-in information.";
 if(lower.includes("make an image")||lower.includes("generate an image"))return "Open Image Studio to create a colorful procedural picture. This is not real AI image generation.";
 if(lower.includes("search the internet"))return "I don't have internet access in this offline version. Local Search can search my built-in knowledge.";
 if(lower.includes("remember"))return "Open Memory to save a fact. You can also type 'remember: your fact' here.";
 if(lower.startsWith("remember:")){
  const fact=q.slice(q.indexOf(":")+1).trim();
  if(fact){memories.push(fact);store("omex20_memories",memories);return "I saved this fact in your browser memory: "+fact;}
 }
 if(lower.includes("what do you remember")){
  return memories.length?"Here are your saved facts:\n"+memories.map((m,i)=>(i+1)+". "+m).join("\n"):"You haven't saved any facts yet. Try 'remember: I like Roblox'.";
 }
 if(lower.includes("divide")||lower.includes("plus")||lower.includes("times")){
  const converted=lower.replace(/what is|calculate|solve/g,"")
   .replace(/divided by/g,"/").replace(/plus/g,"+")
   .replace(/minus/g,"-").replace(/times|multiplied by/g,"*")
   .replace(/power of/g,"^");
  try{if(/^[\d\s()+\-*/^!.]+$/.test(converted.trim()))return "The answer is: "+evaluateMath(converted);}
  catch(e){return "Math error: "+e.message;}
 }
 for(const item of knowledge){
  if(item.keys.some(k=>lower.includes(k)))return item.title+": "+item.text;
 }
 if(lower.includes("roblox")||lower.includes("script")){
  return "I can help with Roblox Luau! Open Code Lab and choose a Roblox script starter. Tell me what the script should do.";
 }
 if(lower.includes("science"))return "Science studies the natural world through observation and experiments. Ask me about gravity, planets, water, or photosynthesis.";
 if(lower.includes("history"))return "History studies people and events from the past. Ask about a particular country, person, or time period.";
 return "I don't have that information in my offline knowledge yet. Try asking in another way, or use Math Lab, Code Lab, or Local Search. I won't pretend to know something I don't.";
}

/* CODE LAB */
let generatedCode="";
function makeCode(){
 const type=document.getElementById("codeType").value;
 const prompt=document.getElementById("codePrompt").value.trim();
 const comment=prompt.replace(/\*\//g,"").slice(0,180);
 const templates={
 html:`<!DOCTYPE html>
<html>
<head><meta charset="UTF-8"><title>My Project</title></head>
<body>
<h1>My Project</h1>
<p>${escapeHTML(prompt||"Welcome to my website!")}</p>
<button onclick="alert('Hello!')">Click me</button>
</body>
</html>`,
 game:`<!DOCTYPE html>
<html>
<head><title>Mini Game</title></head>
<body style="text-align:center;font-family:Arial">
<h1>Click Game</h1>
<p>Score: <span id="score">0</span></p>
<button id="clicker">Click me!</button>
<script>
let score=0;
document.getElementById("clicker").onclick=()=>{
 score++;
 document.getElementById("score").textContent=score;
};
<\/script>
</body>
</html>`,
 lua:`-- OMEX AI PRO Roblox starter
-- Goal: ${comment||"My Roblox game"}
print("Hello from OMEX AI PRO!")

-- Add your game code below`,
 part:`-- Put this Script in ServerScriptService
local part = Instance.new("Part")
part.Name = "OMEXPart"
part.Size = Vector3.new(5, 1, 5)
part.Position = Vector3.new(0, 5, 0)
part.Anchored = true
part.BrickColor = BrickColor.new("Bright blue")
part.Parent = workspace`,
 leader:`-- Put this Script in ServerScriptService
game.Players.PlayerAdded:Connect(function(player)
 local leaderstats = Instance.new("Folder")
 leaderstats.Name = "leaderstats"
 leaderstats.Parent = player

 local coins = Instance.new("IntValue")
 coins.Name = "Coins"
 coins.Value = 0
 coins.Parent = leaderstats
end)`,
 speed:`-- Put this Script inside a Part
local part = script.Parent

part.Touched:Connect(function(hit)
 local character = hit.Parent
 local humanoid = character:FindFirstChildOfClass("Humanoid")
 if humanoid then
  local oldSpeed = humanoid.WalkSpeed
  humanoid.WalkSpeed = 40
  task.wait(5)
  if humanoid.Parent then
   humanoid.WalkSpeed = oldSpeed
  end
 end
end)`
 };
 generatedCode=templates[type];
 document.getElementById("codeOutput").textContent=generatedCode;
}
function downloadCode(){
 if(!generatedCode){alert("Create code first.");return;}
 const type=document.getElementById("codeType").value;
 const ext=type==="html"||type==="game"?"html":"lua";
 downloadFile(generatedCode,"omex-project."+ext,"text/plain");
}
function copyCode(){
 if(!generatedCode){alert("Create code first.");return;}
 navigator.clipboard?.writeText(generatedCode).then(()=>alert("Code copied!")).catch(()=>alert("Copy is unavailable in this browser."));
}

/* HTML MAKER */
let generatedWebsite="";
function escapeHTML(s){
 return String(s).replace(/[&<>"']/g,c=>({
 "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
 })[c]);
}
function makeWebsite(){
 const title=document.getElementById("siteTitle").value||"My Website";
 const desc=document.getElementById("siteDescription").value||"Welcome to my website!";
 const color=document.getElementById("siteColor").value;
 generatedWebsite=`<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>${escapeHTML(title)}</title>
<style>
body{margin:0;background:#101a30;color:white;font-family:Arial;text-align:center}
header{padding:60px 20px;background:${color}}
main{padding:40px}
button{background:${color};color:white;padding:14px 24px;border:0;border-radius:8px}
</style>
</head>
<body>
<header><h1>${escapeHTML(title)}</h1></header>
<main><p>${escapeHTML(desc)}</p><button onclick="alert('Welcome!')">Click me</button></main>
</body>
</html>`;
 document.getElementById("htmlOutput").textContent=generatedWebsite;
}
function downloadWebsite(){
 if(!generatedWebsite){alert("Build a website first.");return;}
 downloadFile(generatedWebsite,"omex-website.html","text/html");
}
function previewWebsite(){
 if(!generatedWebsite){alert("Build a website first.");return;}
 document.getElementById("websitePreview").srcdoc=generatedWebsite;
}

/* IMAGE STUDIO */
function createPicture(){
 const canvas=document.getElementById("art");
 const ctx=canvas.getContext("2d");
 const prompt=document.getElementById("imagePrompt").value.toLowerCase();
 const color=document.getElementById("imageColor").value;
 const gradient=ctx.createLinearGradient(0,0,900,520);
 gradient.addColorStop(0,"#080e27");
 gradient.addColorStop(1,color);
 ctx.fillStyle=gradient;
 ctx.fillRect(0,0,900,520);

 let seed=0;
 for(let i=0;i<prompt.length;i++)seed=(seed*31+prompt.charCodeAt(i))>>>0;
 function random(){
  seed=(seed*1664525+1013904223)>>>0;
  return seed/4294967296;
 }
 if(prompt.includes("sun")||prompt.includes("sunset")){
  ctx.fillStyle="#ffcb70";
  ctx.beginPath();ctx.arc(450,260,100,0,Math.PI*2);ctx.fill();
 }
 if(prompt.includes("car")||prompt.includes("racing")){
  ctx.fillStyle="#ff4444";
  ctx.fillRect(240,330,420,80);
  ctx.fillRect(330,280,230,75);
  ctx.fillStyle="#101321";
  [330,580].forEach(x=>{ctx.beginPath();ctx.arc(x,420,43,0,Math.PI*2);ctx.fill();});
 }
 if(prompt.includes("galaxy")||prompt.includes("space")||prompt.includes("star")){
  for(let i=0;i<120;i++){
   const x=random()*900,y=random()*520,r=1+random()*3;
   ctx.fillStyle="white";
   ctx.beginPath();ctx.arc(x,y,r,0,Math.PI*2);ctx.fill();
  }
 }
 if(prompt.includes("heart")){
  ctx.fillStyle="#ff4778";
  ctx.font="150px Arial";ctx.textAlign="center";ctx.fillText("♥",450,330);
 }
 for(let i=0;i<30;i++){
  const x=random()*900,y=random()*520,r=2+random()*10;
  ctx.fillStyle=i%2?"rgba(255,255,255,.15)":"rgba(100,180,255,.18)";
  ctx.beginPath();ctx.arc(x,y,r,0,Math.PI*2);ctx.fill();
 }
 ctx.fillStyle="white";
 ctx.font="bold 34px Arial";ctx.textAlign="center";
 ctx.fillText(prompt.slice(0,40)||"OMEX AI ART",450,480);
}
function downloadPicture(){
 const canvas=document.getElementById("art");
 const a=document.createElement("a");
 a.download="omex-art.png";a.href=canvas.toDataURL("image/png");a.click();
}
document.getElementById("imageFile").addEventListener("change",e=>{
 const f=e.target.files[0];if(!f)return;
 if(!f.type.startsWith("image/"))return;
 const url=URL.createObjectURL(f);
 const img=document.getElementById("imagePreview");
 img.onload=()=>URL.revokeObjectURL(url);
 img.src=url;
});

/* FILE READER */
document.getElementById("fileInput").addEventListener("change",async e=>{
 const file=e.target.files[0];if(!file)return;
 if(file.size>2000000){
  document.getElementById("fileOutput").textContent="File too large. Maximum 2 MB.";
  return;
 }
 document.getElementById("fileOutput").textContent=await file.text();
});

/* MEMORY */
function saveMemory(){
 const input=document.getElementById("memoryInput");
 const value=input.value.trim();
 if(!value)return;
 memories.push(value);
 memories=memories.slice(-100);
 store("omex20_memories",memories);
 input.value="";
 refreshMemory();
}
function refreshMemory(){
 const list=document.getElementById("memoryList");
 list.innerHTML="";
 memories.forEach((m,i)=>{
  const d=document.createElement("div");
  d.className="card";
  const p=document.createElement("p");p.textContent=m;
  const b=document.createElement("button");
  b.className="danger";b.textContent="Delete";
  b.onclick=()=>{
   memories.splice(i,1);store("omex20_memories",memories);refreshMemory();
  };
  d.append(p,b);list.appendChild(d);
 });
 if(!memories.length)list.textContent="No saved facts yet.";
 document.getElementById("historyInfo").textContent=
  messages.length+" saved chat messages.";
}
function clearMemory(){
 if(!confirm("Delete all saved facts?"))return;
 memories=[];store("omex20_memories",memories);refreshMemory();
}

/* VOICE */
function startVoice(){
 const SpeechRecognition=window.SpeechRecognition||window.webkitSpeechRecognition;
 if(!SpeechRecognition){
  alert("Speech recognition is not supported by this browser. Try a supported browser.");
  return;
 }
 const recognition=new SpeechRecognition();
 recognition.lang="en-US";
 recognition.interimResults=false;
 recognition.onstart=()=>setStatus("LISTENING");
 recognition.onresult=e=>{
  const text=e.results[0][0].transcript;
  document.getElementById("voiceResult").textContent=text;
  document.getElementById("question").value=text;
  sendMessage();
 };
 recognition.onerror=e=>{
  document.getElementById("voiceResult").textContent="Voice error: "+e.error;
  setStatus("OFFLINE MODE");
 };
 recognition.onend=()=>setStatus("OFFLINE MODE");
 recognition.start();
}
function speakLast(){
 if(!lastAnswer){alert("OMEX has not answered yet.");return;}
 if(!("speechSynthesis" in window)){alert("Speech is not supported.");return;}
 speechSynthesis.cancel();
 const utterance=new SpeechSynthesisUtterance(lastAnswer);
 utterance.lang="en-US";
 speechSynthesis.speak(utterance);
}
function stopSpeaking(){
 if("speechSynthesis" in window)speechSynthesis.cancel();
}

/* LOCAL SEARCH */
function localSearch(){
 const q=document.getElementById("searchInput").value.toLowerCase().trim();
 const results=document.getElementById("searchResults");
 results.innerHTML="";
 if(!q){results.textContent="Type something to search.";return;}
 const matches=knowledge.filter(item=>
  item.title.toLowerCase().includes(q)||
  item.text.toLowerCase().includes(q)||
  item.keys.some(k=>k.includes(q)||q.includes(k))
 );
 if(!matches.length){results.textContent="No matching built-in information found. Try another word.";return;}
 matches.forEach(item=>{
  const d=document.createElement("div");
  d.className="card";
  const h=document.createElement("h2");h.textContent=item.title;
  const p=document.createElement("p");p.textContent=item.text;
  d.append(h,p);results.appendChild(d);
 });
}

/* UTILITIES */
function downloadFile(content,name,type){
 const blob=new Blob([content],{type});
 const url=URL.createObjectURL(blob);
 const a=document.createElement("a");
 a.href=url;a.download=name;a.click();
 setTimeout(()=>URL.revokeObjectURL(url),1000);
}
function copyText(id){
 const text=document.getElementById(id).textContent;
 navigator.clipboard?.writeText(text).then(()=>alert("Copied!"))
 .catch(()=>alert("Clipboard access is unavailable."));
}

/* START */
renderMessages();
refreshMemory();
createPicture();
</script>
</body>
</html>
