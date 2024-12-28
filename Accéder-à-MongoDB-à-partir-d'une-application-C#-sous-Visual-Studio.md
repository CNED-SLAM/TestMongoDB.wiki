Voici comment Exploiter une base de données au format MongoDB dan une application de bureau écrite en C#, dans Visual Studio 2022.<br>
La démarche suivante prend exemple la BDD 'chocolatein' contenant juste la collection 'produits', mais bien sûr elle peut s'adapter à n'importe quelle BDD MongoDB. <br>
Le script de la création et du remplissage de la BDD se trouve dans le fichier 'chocolatein.txt', en racine du dépôt actuel. <br>
<br>
Avant tout, il faut créer un nouveau projet (par exemple 'TestMongoDB') de type 'Applicatoin Windows Forms (.NT Framework)'.


<h1>1. Installer le driver MongoDB</h1>
En réalité, une installation préalable du driver n'est pas obligatoire. En effet, lors de l'utilisation de classes spécifiques à MongoDB, dans l'application, des propositions d'installation sont automatiquement faites. <br>
Mais voyons ici la procédure qui permet de faire l'installation en premier. <br>
<br>
Partie "Explorateur de solution", faire un clic droit sur le nom du projet en gras (en dessous de la solution) et choisir "Gérer les packages Nuget". <br>
Au centre, l'onglet "Nuget" s'est ouvert. <br>
En haut à gauche, cliquer sur "Parcourir". <br>
Juste en dessous dans la zone de recherche, taper "mongodb". <br>
Normalement dans les premiers éléments proposés se trouve "MongoDB.Driver" (et non pas "MongoDB.Driver.Core"). Le sélectionner et, à droite, sélectionner le projet puis cliquer sur "Installer". <br>
Une fenêtre "Acceptation de la licence" s'ouvre. Cliquer sur "J'accepte". <br>
Une fois l'installation terminée, fermer cet onglet. 


<h1>2. Créer la classe correspondant à la collection</h1>
Partie "Explorateur de solution," faire un clic droit sur le nom du projet et choisir "Ajouter > Classe". <br>
Dans la fenêtre qui s'ouvre, garder "Classe" sélectionné et, tout en bas, donner le nom (par exemple "produit.cs"). Cliquer sur "Ajouter".<br>

Dans le code de la classe, commencer à créer la propriété correspondant à l'id, en prenant comme type ObjectId de la classe MongoDB.Bson (à importer). Il faut directement encapsuler la propriété de la façon suivante :

<pre><code>public ObjectId Id { get; set; } 
</code></pre>

Attention, même si dans MongoDB, la propriété porte le nom de "_id", vous devez ici lui donner le nom "Id". <br>
Créer les autres propriétés, correspondant aux champs de la collection, en suivant la même logique, mais cette fois avec des types classiques de C#. Par exemple :

<pre><code>public string nom { get; set; } 
</code></pre>

Générer automatiquement le constructeur avec tous les champs excepté l'Id (qui est créé automatiquement dans MongoDB). 


<h1>3. Créer le lien entre la BD de MongoDB et l'application</h1>
Dans le code de l'application (ici, directement dans le formulaire, mais vous verrez plus tard comment gérer le code en MVC), créer une propriété pour se connecter à MongoDB, en important la classe MongoDB.Driver (cet exemple est non sécurisé, en accès direct sans passer par un utilisateur) , en donnant juste l'adresse IP et le port, qui d'ailleurs sont optionnels lorsque l'accès est local :

<pre><code>private MongoClient client = new MongoClient("mongodb://127.0.0.1:27017"); 
</code></pre>

Créer une propriété pour accéder à la base de données, (attention au "I" du début) :

<pre><code>private IMongoDatabase db; 
</code></pre>

Créer une collection de type IMongoCollection pour faire le lien avec la collection dans MongoDB. C'est une collection d'objets du type de la classe précédemment créée pour mémoriser les informations identiques au contenu de la collection dans MongoDB. Par exemple :

<pre><code>private IMongoCollection<Produit> collection; 
</code></pre>

Créer une liste qui permettra de récupérer la collection dans un formatage exploitable dans l'application. Par exemple :

<pre><code>private List<Produit> lesProduits = new List<Produit>(); 
</code></pre>

Dans une méthode (par exemple au chargement du formulaire), Valoriser db pour le lier à la base de données MongoDB. Par exemple :

<pre><code>db = client.GetDatabase("chocolatein"); 
</code></pre>

Valoriser collection pour la lier à la collection dans MongoDB. Par exemple :

<pre><code>collection = db.GetCollection<Produit>("produits"); 
</code></pre>


<h1>4. Gérer les opérations CRUD sur la collection MongoDB</h1>

<h2>4A. Récupérer le contenu d'une collection MongoDB dans une liste</h2>
Le contenu de la collection peut être récupéré dans une liste d'objets du type de la classe créée pour faire le lien avec la collection. Par exemple :

<pre><code>lesProduit = collection.AsQueryable().ToList<Produit>(); 
</code></pre>

<h2>4B. Ajouter un document dans la collection MongoDB</h2>
Créer un objet du type de la classe liée à la collection. Par exemple :

<pre><code>Produit produit = new Produit ("rocher_gourmand", "Rocher gourmand", "Rocher en chocolat avec éclats de caramel", "boite de 4", "", "chocolats", 0); 
</code></pre>

Demander à insérer cet objet dans la collection. Par exemple :

<pre><code>collection.InsertOne(produit); 
</code></pre>

À tout moment, il est possible de contrôler les modifications dans la base de données MongoDB, en allant dans la console et en utilisant la fonction find(). Par exemple :

<pre><code>db.produits.find().pretty(); 
</code></pre>

<h2>4C. Supprimer des documents de la collection MongoDB</h2>
Appliquer la méthode DeleteMany sur la collection, en précisant les critères de suppression. Par exemple :

<pre><code>collection.DeleteMany(p => p.ud == "rocher_gourmand"); 
</code></pre>

<h2>4D. Modifier des documents de la collection MongoDB</h2>
Utiliser la méthode UpdateMany sur la collection, en précisant les critères pour repérer les documents concernés (en premier paramètre) et la modification à apporter (en second paramètre). La modification est un objet de type UpdateDefinition. Par exemple :

<pre><code>UpdateDefinition<Produit> update = Builders<Produit>.Update.Set(p => p.gmme, "produits_de_saison"); 
collection.UpdateMany(p => p.gamme == "produits_rares", update);
</code></pre>
