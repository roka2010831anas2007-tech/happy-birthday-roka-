<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>إلى رقية ❤️</title>
<style>
*{box-sizing:border-box;font-family:tahoma}
body{margin:0;height:100vh;display:flex;align-items:center;justify-content:center;overflow:hidden;background:linear-gradient(#18001f99,#ff77aa99),url("https://images.unsplash.com/photo-1519608487953-e999c86e7455") center/cover}
.heart{position:absolute;top:-20px;color:#fff;animation:f 8s linear infinite;font-size:16px}
@keyframes f{to{transform:translateY(110vh)}}
.box{width:80%;max-width:350px;padding:18px 12px;text-align:center;background:#ffffff33;backdrop-filter:blur(15px);border-radius:22px;color:white}
.box h1{font-size:25px}.box h2{font-size:20px}.box p{font-size:14px;line-height:1.6}
input,button{width:100%;padding:10px;border:0;border-radius:25px;margin-top:10px;font-size:15px}
button{background:#ff4081;color:white}
#page{display:none}
.message{background:white;color:#444;padding:12px;border-radius:20px;line-height:1.8;margin-top:12px;font-size:15px;white-space:pre-line}
</style>
</head>
<body>

<div class="box" id="login">
<h1>❤️</h1>
<h2>إلى رقية</h2>
<p>رقية ❤️<br>في حاجة صغيرة اتعملت مخصوص عشانك...<br>مكان بسيط فيه كلام من القلب ليكي.</p>
<input id="pass" placeholder="كلمة السر">
<button onclick="openMsg()">افتحي الرسالة 💌</button>
</div>

<div class="box" id="page">
<h1>كل سنة وانتي طيبة يا رقية ❤️</h1>
<div class="message" id="text"></div>
</div>

<script>
for(let i=0;i<30;i++){
let h=document.createElement("div");
h.className="heart";
h.innerHTML="❤️";
h.style.left=Math.random()*100+"%";
h.style.animationDelay=Math.random()*8+"s";
document.body.appendChild(h)
}

let msg=`
رقية ❤️

عملتلك الصفحة دي مخصوص عشان تبقى حاجة ليكي لوحدك،
حاجة بسيطة لكن فيها جزء من إحساسي ناحيتك وكل الكلام اللي نفسي أقولهولك.

وجودك في حياتي بقى حاجة مميزة عندي،
وبقيت بفرح بالحاجات الصغيرة اللي بينا وبالأوقات اللي بنقضيها سوا.

أتمنى دايمًا تفضلي مبسوطة،
وتفضلي بنفس القلب الجميل اللي خلاني أحب وجودك في حياتي.

كل سنة وانتي طيبة يا رقية ❤️
`;

function openMsg(){
if(document.getElementById("pass").value=="2010/8/31"){
document.getElementById("login").style.display="none";
document.getElementById("page").style.display="block";
let i=0;
let t=setInterval(()=>{
document.getElementById("text").innerHTML+=msg[i++];
if(i>=msg.length)clearInterval(t)
},45);
}
}
</script>

</body>
</html>
