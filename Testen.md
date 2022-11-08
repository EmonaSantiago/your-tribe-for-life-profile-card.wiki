Flip animatie doet het: 
🟣 CSS animatie
voorbeeld code
 
  .flip-card:hover .flip-card-inner {

    transform: rotateY(180deg);

  }

  
  .flip-card-front, .flip-card-back {

    position: absolute;

    width: 100%;

    height: 100%;

    -webkit-backface-visibility: hidden;

    backface-visibility: hidden;

  }
  
