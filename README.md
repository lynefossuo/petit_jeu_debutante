# On commence par créer le fichier HTML
<!DOCTYPE html>
<html lang="fr">  
    <head>
        <meta charset="uft-8">
   
  <title> POINSSEU POINTES </title>
  <link rel="stylesheet" href="exercice1.css"></link>
</head>
<body>
<h1>LET'S PLAY</h1>
<div class="container">
    <div class="box" >
<p>Vous avez deux secondes pour cliquer sur l'image</p>
<p>temps: 00:0<span id="tm">2</span></p>
<p >score:<span id="phs">0</span></p>
<p id="gover"></p> 
<p id="rcd"></p>
    </div>
</div>
<img src="https://allegro-informatique.fr/wp-content/uploads/2024/05/Quest-ce-quun-outil-informatique-et-comment-le-definir.png" width="150" height="100" id="btnclick">
    <table>     

</body>
</html>


# Ensuite le ficher css exercice1.css que l'on a eu a inséré dans le code html

body{
   background-image: url(https://p4.wallpaperbetter.com/wallpaper/294/485/169/stars-sky-universe-starry-night-wallpaper-preview.jpg);
    text-align: center;
   

}
img {
    position: absolute;
}

   

p{
    font-size: large;
    font-family: fantasy;
}

h1{
color: blanchedalmond;

font-size:xx-large;}


html, body {
  height: 100%;
  margin: 0;
}

.container {
  display: flex;
  justify-content: center; /* centre horizontalement */
  height: 70%;
}

.box {
  width: 500px;
  height: 400px;
  background-color: lightblue;
}


# Et enfin le script javascript

<script>
   let image = document.querySelector("#btnclick");
   const duration = 2;
   let phrase =document.querySelector("#phs")
   let scorefinal=document.querySelector("#phs")
   let currentscore= 0;
   let setX =200;
   let setY =150;
   let sec= document.querySelector("#tm")
   let currenttime=duration;
   let timer = null;
   let demarrerjeu = false;
   let record=0;


    
    function deplacerimage(){
            setX = Math.random() * 700;
            setY = Math.random() * 300;
            image.style.left = setX + "px";
            image.style.top = setY + "px";
        
    }

    function demarrerminuteur(){
        timer = setInterval(() => {
            currenttime--;
            sec.textContent= currenttime;
            


            if (currenttime <=0){
                clearInterval(timer);
                GameOver();
            }
        }, 1000);
            
        }
              
    image.addEventListener("click", () => {

    if (!demarrerjeu) {
    demarrerjeu = true;
    demarrerminuteur();
    currenttime=2;
    currentscore=0;
    record=0;
    }
    
    record += currenttime;
    currentscore++;
    scorefinal.textContent = currentscore;
    

    currenttime = duration; 
    sec.textContent = currenttime;

    deplacerimage();
  });

     
    function GameOver() {
   document.querySelector("#gover").textContent = "Fin de la partie ! Score : " + currentscore;
   document.querySelector("#rcd").textContent="Record : " + record.toFixed(2) + "s";
   demarrerjeu=false;

  }

  # A présent le jeu est crée testez-le

