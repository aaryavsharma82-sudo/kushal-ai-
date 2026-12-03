# kushal-ai-
lkushal ai personal assistant 

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>KUSHAL AI - Your AI Assistant</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#080d18;color:#f5f7ff;
font-family:Arial,sans-serif;display:flex;height:100vh}
.sidebar{width:245px;background:#101827;padding:22px;
display:flex;flex-direction:column;gap:18px}
.logo{font-size:25px;font-weight:bold;color:#8b9cff}
button{cursor:pointer;border:0;border-radius:10px;
padding:12px;background:#28365b;color:white}
.new{background:#344b87}
.small{background:transparent;border:1px solid #344057}
main{flex:1;display:flex;flex-direction:column;min-width:0}
header{padding:19px 25px;border-bottom:1px solid #253047;
display:flex;justify-content:space-between}
#chat{flex:1;overflow:auto;padding:25px;
width:100%;max-width:850px;margin:auto}
.welcome{text-align:center;margin:12vh auto 35px}
.welcome h1{font-size:36px}
.welcome p{color:#99a7c1}
.message{padding:16px;margin:15px 0;border-radius:14px;
line-height:1.65;white-space:pre-wrap;overflow-wrap:anywhere}
.user{background:#243557;margin-left:12%}
.ai{background:#151f31;margin-right:12%}
form{width:100%;max-width:850px;margin:0 auto 25px;
padding:0 20px;display:flex;gap:10px}
input{min-width:0;flex:1;background:#151f31;
border:1px solid #344057;border-radius:13px;
padding:16px;color:white;font-size:15px;outline:none}
.send{background:#6379ec;font-size:17px}
footer{text-align:center;color:#75819b;font-size:11px;
padding:0 10px 12px}
#keyBox{padding:12px;background:#151f31;
border-radius:12px;display:none}
#keyBox input{width:100%;margin:8px 0}
@media(max-width:650px){
.sidebar{width:65px;padding:12px 7px;align-items:center}
.sidebar .words{display:none}
.logo{font-size:18px}
.welcome h1{font-size:27px}
#chat{padding:14px}
.user{margin-left:4%}.ai{margin-right:4%}
}
</style>
</head>
<body>
<aside class="sidebar">
 <div class="logo">✦ K<span class="words">USHAL AI</span></div>
 <button class="new" onclick="newChat()">＋ <span class="words">New chat</span></button>
 <button class="small" onclick="toggleKey()">⚙ <span class="words">API settings</span></button>
 <div id="keyBox">
  <small>Gemini API key</small>
  <input id="apiKey" type="password" placeholder="Paste your API key">
  <button onclick="saveKey()">Save key</button>
 </div>
 <div style="margin-top:auto;color:#8491a9;font-size:12px">
  <span class="words">Free AI assistant</span>
 </div>
</aside>
<main>
<header>
 <strong>KUSHAL AI</strong>
 <span style="color:#8b9cff">● Gemini AI</span>
</header>
<section id="chat">
 <div class="welcome" id="welcome">
  <h1>✦ Hello, I'm Kushal.</h1>
  <p>Your intelligent AI assistant. What would you like to know?</p>
 </div>
</section>
<form id="form">
 <input id="prompt" placeholder="Ask KUSHAL AI anything..." autocomplete="off">
 <button class="send" type="submit">➤</button>
</form>
<footer>AI can make mistakes. Check important information.</footer>
</main>
<script>
const chat=document.getElementById('chat');
const promptBox=document.getElementById('prompt');
let history=[];
function toggleKey(){
 const b=document.getElementById('keyBox');
 b.style.display=b.style.display==='block'?'none':'block';
}
function saveKey(){
 const key=document.getElementById('apiKey').value.trim();
 if(!key)return alert('Enter your Gemini API key');
 sessionStorage.setItem('kushal_key',key);
 alert('API key saved for this browser session!');
 toggleKey();
}
function newChat(){
 history=[];
 chat.innerHTML='<div class="welcome"><h1>✦ Hello, I am Kushal.</h1><p>What would you like to know?</p></div>';
}
function addMessage(text,type){
 const d=document.createElement('div');
 d.className='message '+type;
 d.textContent=text;
 chat.appendChild(d);
 chat.scrollTop=chat.scrollHeight;
 return d;
}
document.getElementById('form').addEventListener('submit',async e=>{
 e.preventDefault();
 const prompt=promptBox.value.trim();
 if(!prompt)return;
 const key=sessionStorage.getItem('kushal_key');
 if(!key){
  toggleKey();
  alert('Please add your Gemini API key in API settings first.');
  return;
 }
 document.getElementById('welcome')?.remove();
 promptBox.value='';
 addMessage(prompt,'user');
 const answer=addMessage('Kushal is thinking...','ai');
 history.push({role:'user',parts:[{text:prompt}]});
 try{
  const response=await fetch(
   'https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key='+encodeURIComponent(key),
   {
    method:'POST',
    headers:{'Content-Type':'application/json'},
    body:JSON.stringify({
     system_instruction:{parts:[{text:
      'You are KUSHAL AI, a helpful, intelligent and friendly assistant. Give clear, accurate and useful answers. Explain your reasoning in a concise way without revealing private internal reasoning.'
     }]},
     contents:history
    })
   }
  );
  const data=await response.json();
  if(!response.ok)throw new Error(data.error?.message||'API request failed');
  const result=data.candidates?.[0]?.content?.parts
    ?.map(p=>p.text||'').join('')||'No answer returned.';
  answer.textContent=result;
  history.push({role:'model',parts:[{text:result}]});
 }catch(err){
  answer.textContent='Sorry! '+err.message+
   '\nCheck your API key, internet connection and Gemini quota.';
  history.pop();
 }
 chat.scrollTop=chat.scrollHeight;
});
</script>
</body>
</html>
