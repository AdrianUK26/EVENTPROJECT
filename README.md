# EVENTPROJECT
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta http-equiv="X-UA-Compatible" content="ie=edge" />
    <link rel="stylesheet" type="text/css" href="layout2.css">
    <link rel="stylesheet" type="text/css" href="nav.css">
    <script src="checkform.js"></script>
  
  
  
    <title>Watch - Home</title>
  </head>
  <body id="demo">
    
        <button class="btn btn-1"></button>
        <button class="btn btn-2"></button>
        <button class="btn btn-3"></button>
        <button class="btn btn-4"></button>
        <button class="btn btn-5"></button>
        <button class="btn btn-6"></button>
        <button class="btn btn-7"></button>
        <button class="btn btn-8"></button>
    
      <script>
        let btns = document.getElementsByClassName("btn");
        for(let i = 0; i < btns.length; i++) {
          btns[i].addEventListener("click",function() {
            let buttonStyle = getComputedStyle(this);
            let buttonBgColor = buttonStyle["backgroundColor"];
            document.body.style.backgroundColor = buttonBgColor;
        }); 
      }
      </script>
   


      <header>
        <h1>You-Watch</h1>
        <body id="demo">
          <button style="background:grey; float:left;" type="large" onclick="myFunctionlrg()">Large</button>
          <button style="background:grey; float:left;" type="small" onclick="myFunctionsml()">Small</button> 
          <script>
              function myFunctionlrg() {
                document.getElementById("demo").style.fontSize = "Large";
              }
              
              function myFunctionsml() {
                document.getElementById("demo").style.fontSize = "Small";
              }
              </script>
         
      </header>
      
      

  
  <nav>
    <ul>
      <li>
        <a title="Back to home" href="index.html">Home</a>
      </li>

      <li>
        <a title="whats on the omega page" href="Omega.html">Omega </a>
      </li>

      <li>
        <a title="whats on the seiko page" href="Seiko.html">Seiko </a>
      </li>

      <li>
        <a title="whats on the rolex page" href="Rolex.html">Rolex</a>
      </li>

      <li>
        <a title="whats on the cartier page" href="Cartier.html">Cartier</a>
      </li>

      <li>
        <a title="whats on the giftset page" href="Giftset.html">Giftset</a>
      </li>

      <li>
        <a title="whats on the offer page" href="Offer.html">Offer</a>
      </li>

      <li>
        <a title="contact me" href="contact.html">Contact</a>
      </li>
    </ul>
  </nav>

    <!--main area-->
    <main>
      
        </p>
        </div>
      </div>
      <!--close home_banner-->
      
      <!--start of main content-->
      
        <p>
          <style type="text/css">
            #slider {
              overflow: hidden;
            }
            #slider figure {
              position: relative;
              width: 500%;
              margin: 0;
              left: 0;
              animation: 20s slider infinite;
            }
            #slider figure img {
              float: left;
              width: 20%;
            }
      
            @keyframes slider {
              0% {
                left: 0;
              }
              20% {
                left: 0;
              }
              25% {
                left: -100%;
              }
              45% {
                left: -100%;
              }
              50% {
                left: -200%;
              }
              70% {
                left: -200%;
              }
              95% {
                left: -300%;
              }
              100% {
                left: -400%;
              }
            }
          </style>
        </head>
        <body>
          <div id="slider">
            <figure>
              <img src="img/home/homebanner1.jpg" />
              <img src="img/home/homebanner2.jpg" />
              <img src="img/home/homebanner3.jpg" />
              <img src="img/home/homebanner2.jpg" />
              <img src="img/home/homebanner1.jpg" />
            </figure>
          </div>
        </body>
        </p>
      </div>
    </div>





      <body>
    
       <h4> EXAMPLE OF WATCHES WE SELL </h4>
      


      
        <div class="prod_box">
          <div class="prod_pic">
      <img alt="Diamond Twist" 
           src="img/home/seikobanner2.jpg" />
      
           <div class="prod_price">
        <h2>Seiko</h2>
    <h3>£2,305</h3>
    
            </div>
          </div>
        </div>
      </div>
    </div>
  
  
  
  
   
    <div class="prod_box">
      <div class="prod_pic">
  <img alt="Blue/Black Pearl Watch" src="img/home/omegabanner2.jpg" />
  <div class="prod_price">
  <h2>Omega</h2>
  <h3>£5,000</h3>
        </div>
      </div>
    </div>
  </div>
  </div>



  <div class="prod_box">
    <div class="prod_pic">
  <img alt="Oceanic Blue Silver Cartier Watch" src="img/home/cartierbanner2.jpg" />
  <div class="prod_price">
  <h2>Cartier</h2>
  <h3>£13,435</h3>

      </div>
    </div>
  </div>
  </div>
  </div>
  
  </div>
    <!--footer of the page -->
    <footer>
      <h5>&copy; You-Watch 2023</h5>
      <h5>400876876 Hotline Number</h5>
    </footer>
    
  </body>
</style>
</main>
</html>

