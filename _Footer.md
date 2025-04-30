/* Style global de la page */
html, body {
  margin: 0;
  padding: 0;
  height: 100%;
  font-family: Arial, sans-serif;
  position: relative;
  z-index: 1;
}

/* Image de fond en transparence */
body::before {
  content: "";
  position: fixed;
  top: 0; left: 0;
  right: 0; bottom: 0;
  background-image: url("recette.png");
  background-size: cover;
  background-repeat: no-repeat;
  background-position: center;
  opacity: 0.08;
  z-index: 0;
  pointer-events: none;
}

/* Titre principal */
h1 {
  color: rgb(37, 27, 27);
  text-align: center;
  font-size: 2.5em;
  margin-top: 40px;
}

/* Conteneur principal */
.content {
  text-align: center;
  padding: 40px;
  z-index: 1;
  position: relative;
}

/* Chaque bloc de recette */
.recette-plat {
  margin: 50px;
}

/* Disposition flexible pour l'image et le texte */
.content-flex {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 20px;
  flex-wrap: wrap;
}

/* Image des recettes */
.image img {
  width: 100%;
  max-width: 500px;
  border-radius: 10px;
  box-shadow: 0 0 10px #ccc;
}

/* Conteneur de texte de recette */
.recette {
  flex: 1;
  max-width: 600px;
  background-color: #fff7ef;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 0 10px #ddd;
}

/* Titres de section dans la recette */
.recette h2 {
  color: #d35400;
}

/* Classes spécifiques à chaque image */
.haricot,
.bouillon {
  width: 300px;
  margin-top: 0;
}

/* Styles du corps de la page */
body {
  font-family: Arial, sans-serif;
  background: #fff5ee;
  margin: 20px;
  color: #333;
}

/* Titres */
h2 {
  color: #333;
  font-size: 1.8em;
}

/* Conteneur flex pour aligner les éléments (image + texte) */
.container {
  display: flex;
  align-items: flex-start;
  gap: 20px;
  margin-top: 20px;
  flex-wrap: wrap;
}

/* Style des images des plats */
img {
  width: 400px;
  height: auto;
  border-radius: 10px;
  box-shadow: 0 0 10px #aaa;
}

/* Fiche de recette (conteneur pour chaque recette) */
.fiche {
  background-color: rgba(255, 248, 220, 0.9);
  padding: 20px;
  border-radius: 10px;
  width: 50%;
  box-shadow: 0 0 10px #ccc;
}

/* Style pour le titre de chaque recette */
.titre {
  color: orange;
  font-size: 1.6em;
}

/* Liste d'ingrédients et étapes */
ul, ol {
  margin-top: 0;
  margin-bottom: 10px;
}

li {
  margin-bottom: 5px;
}

/* Taille et style des images spécifiques des recettes */
img.plat {
  width: 500px; /* Taille proche de celle de l'image exemple */
  height: auto;
  border-radius: 10px;
  box-shadow: 2px 2px 8px rgba(0, 0, 0, 0.4);
}

/* Style du corps de la page (couleur de fond et marges) */
body {
  font-family: Arial, sans-serif;
  background: #fff8f0;
  padding: 20px;
  color: #333;
}

/* Style spécifique des titres */
h1 {
  text-align: center;
  color: #b94e00;
  margin-bottom: 40px;
}

/* Conteneur des recettes */
.container {
  display: flex;
  align-items: flex-start;
  gap: 20px;
  margin-top: 30px;
  flex-wrap: wrap;
}

/* Style des images des plats */
img.plat {
  width: 400px;
  border-radius: 10px;
  box-shadow: 0 0 10px #ccc;
}

/* Style de chaque fiche de recette */
.recette {
  background: #fff;
  padding: 20px;
  border-radius: 10px;
  max-width: 600px;
  box-shadow: 0 0 10px #ddd;
  flex: 1;
}

/* Titres de chaque recette */
h2 {
  color: #d2691e;
  font-size: 1.8em;
}
