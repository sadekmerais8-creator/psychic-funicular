

<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Smart sadek Pro</title>

<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700;900&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Cairo,Tahoma;
}


body{

min-height:100vh;
display:flex;
align-items:center;
justify-content:center;
padding:20px;

background:
linear-gradient(135deg,#020617,#2563eb,#06b6d4);

background-size:300% 300%;
animation:bg 10s infinite alternate;

}


@keyframes bg{

from{
background-position:left;
}

to{
background-position:right;
}

}



.container{

width:100%;
max-width:950px;

background:rgba(255,255,255,.15);

backdrop-filter:blur(20px);

border-radius:30px;

padding:30px;

box-shadow:
0 20px 50px rgba(0,0,0,.35);

color:white;

}



h1{

text-align:center;

font-size:35px;

margin-bottom:30px;

}



.top{

display:grid;

grid-template-columns:1fr 60px 1fr;

gap:15px;

}



select,
textarea,
button{

border:none;

border-radius:15px;

padding:15px;

font-size:16px;

}



select{

background:white;

color:#111;

}



textarea{

width:100%;

height:180px;

margin-top:20px;

resize:none;

}



button{

background:#2563eb;

color:white;

cursor:pointer;

transition:.3s;

font-weight:bold;

}



button:hover{

transform:scale(1.05);

background:#1d4ed8;

}



.actions{

display:flex;

gap:10px;

margin-top:15px;

flex-wrap:wrap;

}



.actions button{

flex:1;

}



.info{

margin-top:10px;

font-size:14px;

opacity:.8;

}



.dark{

background:#020617;

}



.loader{

display:none;

text-align:center;

margin:15px;

}



.circle{

width:35px;

height:35px;

border:5px solid white;

border-top-color:transparent;

border-radius:50%;

animation:spin 1s linear infinite;

margin:auto;

}


@keyframes spin{

100%{
transform:rotate(360deg);
}

}



</style>

</head>


<body>


<div class="container">


<h1>
🌍 Smart sadek Pro
</h1>



<div class="top">


<select id="from">

<option value="ar">
العربية
</option>

<option value="en">
English
</option>

<option value="fr">
Français
</option>

<option value="es">
Español
</option>

<option value="de">
Deutsch
</option>

<option value="it">
Italiano
</option>

<option value="zh">
中文
</option>


</select>



<button onclick="swap()">
⇄
</button>



<select id="to">

<option value="en">
English
</option>


<option value="ar">
العربية
</option>


<option value="fr">
Français
</option>


<option value="es">
Español
</option>


<option value="de">
Deutsch
</option>


<option value="it">
Italiano
</option>


<option value="zh">
中文
</option>


</select>


</div>




<textarea id="text"
placeholder="اكتب النص هنا..."></textarea>



<div class="info">

الكلمات:
<span id="count">
1000
</span>

</div>



<div class="actions">

<p id="text-to-change"> اعدادات الترجمة.</p>
<button onclick="changeText()">تحديث النص</button>
<button onclick="showAlert()">تحديث</button>

<script>
function changeText() {
    document.getElementById("text-to-change").style.color = "red";
}
</script>

<!-- زر بسيط مع تفعيل حدث النقر -->
<button onclick="showAlert()">ترجمة</button>

<script>
function showAlert() {
    alert("");
}
</script>


<button onclick="copyText()">
📋 نسخ
</button>


<button onclick="speak()">
🔊 نطق
</button>


<button onclick="downloadText()">
⬇ تحميل
</button>


<button onclick="darkMode()">
🌙
</button>


</div>



<div class="loader" id="loader">

<div class="circle"></div>

<script>
function changeText() {
    document.getElementById("text-to-change").style.color = "red";
}
</script>

<!-- زر بسيط مع تفعيل حدث النقر -->
<button onclick="showAlert()">جاري الترجمة....</button>

<script>
function showAlert() {
    alert("");
}
</script>

</div>



<textarea id="result"
readonly
placeholder="الترجمة تظهر هنا">
</textarea>
<h1>شكرا على الزيارة</h1>


</div>





<script>
// ===== ترجمة من الكاميرا =====

function openCamera(){

document.getElementById("cameraInput").click();

}



document.getElementById("cameraInput")
.addEventListener("change", async function(e){


let image=e.target.files[0];


if(!image){
return;
}



document.getElementById("ocrStatus").innerHTML=
"🔍 جاري قراءة النص من الصورة...";



const result = await Tesseract.recognize(

image,

"eng",

{

logger:m=>{

console.log(m);

}

}

);



let extracted =
result.data.text;



document.getElementById("text").value =
extracted;



document.getElementById("ocrStatus").innerHTML=
"✅ تم استخراج النص";


});

let text=
document.getElementById("text");


text.oninput=function(){

document.getElementById("count").innerHTML=
text.value.trim().split(/\s+/).length;

}




function swap(){

let a=document.getElementById("from");

let b=document.getElementById("to");


let temp=a.value;

a.value=b.value;

b.value=temp;


}




async function translateText(){


let value=text.value;


if(!value){

alert("اكتب نصا");

return;

}



document.getElementById("loader").style.display="block";


try{


let res=await fetch(
"https://libretranslate.com/translate",
{


method:"POST",

headers:{

"Content-Type":"application/json"

},


body:JSON.stringify({

q:value,

source:document.getElementById("from").value,

target:document.getElementById("to").value,

format:"text"


})


});


let data=await res.json();



document.getElementById("result").value=
data.translatedText;



}

catch(e){


document.getElementById("result").value=
"حدث خطأ في الاتصال بالخدمة";


}



document.getElementById("loader").style.display="none";


}





function copyText(){


navigator.clipboard.writeText(

document.getElementById("result").value

);


alert("تم النسخ");


}




function speak(){


let speech=
new SpeechSynthesisUtterance(
document.getElementById("result").value
);


speech.lang=
document.getElementById("to").value;


speechSynthesis.speak(speech);


}





function downloadText(){


let blob=
new Blob(
[
document.getElementById("result").value
],
{
type:"text/plain"
}
);



let a=document.createElement("a");

a.href=
URL.createObjectURL(blob);


a.download="translation.txt";


a.click();


}




function darkMode(){

document.body.classList.toggle("dark");

}


</script>

<div class="camera-box">

<button onclick="openCamera()">
📷 فتح الكاميرا
</button>

<input 
type="file" 
id="cameraInput"
accept="image/*"
capture="environment"
style="display:none"
>

<p id="ocrStatus"></p>

</div>


<script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
</body>
</html><!-- أدوات إضافية -->

<div class="actions">

<button onclick="voiceInput()">
🎤 صوت
</button>

<button onclick="clearAll()">
🗑 حذف
</button>

<button onclick="saveFavorite()">
⭐ حفظ
</button>

<button onclick="showHistory()">
🕘 السجل
</button>

</div>


<div id="historyBox"></div>


<script>// ===== اللغات =====

const languages = {

"auto":"اكتشاف اللغة",
"ar":"العربية",
"en":"English",
"fr":"Français",
"es":"Español",
"de":"Deutsch",
"it":"Italiano",
"pt":"Português",
"ru":"Русский",
"zh":"中文",
"ja":"日本語",
"ko":"한국어",
"tr":"Türkçe",
"hi":"हिन्दी",
"ur":"اردو",
"fa":"فارسی",
"nl":"Nederlands",
"pl":"Polski",
"sv":"Svenska",
"no":"Norsk",
"da":"Dansk",
"fi":"Suomi",
"el":"Ελληνικά",
"he":"עברית",
"id":"Indonesia",
"ms":"Malay",
"th":"ไทย",
"vi":"Tiếng Việt",
"uk":"Українська",
"cs":"Čeština",
"ro":"Română",
"hu":"Magyar",
"bg":"Български",
"sk":"Slovenčina",
"hr":"Hrvatski",
"sr":"Српски",
"ca":"Català",
"sw":"Kiswahili"

};



let from =
document.getElementById("from");

let to =
document.getElementById("to");



for(let code in languages){

from.innerHTML +=
`
<option value="${code}">
${languages[code]}
</option>
`;


to.innerHTML +=
`
<option value="${code}">
${languages[code]}
</option>
`;

}



from.value="ar";

to.value="en";




// ===== ترجمة تلقائية =====

// 1. تعريف متغير المؤقت أولاً
let timer; 

// 2. اختيار العنصر وإضافة مستمع الحدث له
document.getElementById("text").addEventListener("input", function() { 
    // 3. إلغاء المؤقت السابق عند استمرار الكتابة
    clearTimeout(timer); 
    
    // 4. إعداد مؤقت جديد ينتظر 800 مللي ثانية
    timer = setTimeout(() => { 
        if (this.value.trim().length > 2) { 
            translateText(); 
        } 
    }, 800); 
});

// ===== تبديل اللغات والنص =====


function swap(){


let temp=from.value;

from.value=to.value;

to.value=temp;



let txt=
document.getElementById("text");


let result=
document.getElementById("result");



let t=txt.value;

txt.value=result.value;

result.value=t;


}



// ====== إدخال صوتي ======

function voiceInput(){

const SpeechRecognition =
window.SpeechRecognition ||
window.webkitSpeechRecognition;


if(!SpeechRecognition){

alert("المتصفح يدعم الصوت");

return;

}


let recognition=new SpeechRecognition();


recognition.lang=
document.getElementById("from").value;


recognition.start();


recognition.onresult=function(e){

document.getElementById("text").value=
e.results[0][0].transcript;

};


}



// ===== مسح =====

function clearAll(){

document.getElementById("text").value="";

document.getElementById("result").value="";

}



// ===== تبديل مع النص =====

function swap(){

let from=
document.getElementById("from");

let to=
document.getElementById("to");


let temp=
from.value;


from.value=
to.value;


to.value=
temp;



let a=
document.getElementById("text").value;


let b=
document.getElementById("result").value;


document.getElementById("text").value=b;

document.getElementById("result").value=a;


}




// ===== حفظ التاريخ =====


function saveHistory(){


let old=
JSON.parse(
localStorage.getItem("history") || "[]"
);


old.unshift({

text:
document.getElementById("text").value,

result:
document.getElementById("result").value,

date:
new Date().toLocaleString()

});


localStorage.setItem(
"history",
JSON.stringify(old.slice(0,20))
);


}




// نعدل الترجمة لحفظ التاريخ

let oldTranslate=translateText;


translateText=async function(){

await oldTranslate();

saveHistory();

}




// ===== المفضلة =====


function saveFavorite(){


let fav=
JSON.parse(
localStorage.getItem("fav") || "[]"
);


fav.push({

text:
document.getElementById("text").value,


result:
document.getElementById("result").value

});


localStorage.setItem(
"fav",
JSON.stringify(fav)
);


alert("تم الحفظ ⭐");


}



// ===== عرض السجل =====


function showHistory(){


let data=
JSON.parse(
localStorage.getItem("history") || "[]"
);


let box=
document.getElementById("historyBox");


box.innerHTML="";


data.forEach(item=>{


box.innerHTML+=`

<div style="
background:white;
color:black;
padding:15px;
margin:10px;
border-radius:15px">

<b>
${item.text}
</b>

<br>

${item.result}

<br>

small>${item.date}</small>


</div>

`;


});


}





// اختصار Ctrl + Enter

document.addEventListener(
"keydown",
function(e){

if(e.ctrlKey && e.key==="Enter"){

translateText();

}

});


</script><select id="from"></select>

<button onclick="swap"()>⇄</button>

<select id="to"></select› 
><head><meta name="description" content="Smart Translate - ترجمة النصوص والصور والصوت بأكثر من لغة">
<meta name="keywords" content="translate, translator, ترجمة, مترجم"></head>
