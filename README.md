<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Quiz CE Togo</title>

<style>
body{
  font-family: Arial;
  background: linear-gradient(to right, #fde68a, #bfdbfe, #bbf7d0);
  padding:20px;
  text-align:center;
}

.card{
  background:white;
  padding:20px;
  border-radius:15px;
  max-width:500px;
  margin:auto;
  box-shadow:0 5px 15px rgba(0,0,0,0.2);
}

input,button{
  padding:10px;
  width:90%;
  margin-top:10px;
  border-radius:10px;
}

button{
  background:#2563eb;
  color:white;
  border:none;
}
</style>
</head>

<body>

<div class="card">

<h2>🏫 Quiz Culture Générale CE (Togo 🇹🇬)</h2>

<input id="name" placeholder="Nom de l’enfant">

<p id="question"></p>

<input id="answer" placeholder="Ta réponse">

<button onclick="check()">Valider</button>

<h3 id="score"></h3>

<button onclick="downloadDiploma()">🏅 Diplôme PDF</button>

</div>

<script>

let questions = [
 {q:"Quelle est la capitale du Togo ?", a:"Lomé"},
 {q:"Dans quel continent ?", a:"Afrique"},
 {q:"Langue officielle ?", a:"Français"},
 {q:"Quelle mer au sud ?", a:"Océan Atlantique"},
 {q:"Planète ?", a:"Terre"}
];

let index = 0;
let score = 0;

document.getElementById("question").innerText = questions[0].q;

function check(){
 let ans = document.getElementById("answer").value;
 if(ans.toLowerCase().trim() === questions[index].a.toLowerCase()){
   score++;
 }

 index++;

 if(index < questions.length){
   document.getElementById("question").innerText = questions[index].q;
   document.getElementById("answer").value = "";
 } else {
   document.getElementById("score").innerText =
   "🎉 Score final : " + score + "/" + questions.length;
 }
}

function downloadDiploma(){
 let name = document.getElementById("name").value;
 let text =
 "DIPLOME DE REUSSITE\n\n" +
 "Nom: " + name + "\n" +
 "Score: " + score + "/" + questions.length + "\n\n" +
 "🇹🇬 République Togolaise";

 let blob = new Blob([text], {type:"text/plain"});
 let url = URL.createObjectURL(blob);

 let a = document.createElement("a");
 a.href = url;
 a.download = "diplome.txt";
 a.click();
}

</script>

</body>
</html>
