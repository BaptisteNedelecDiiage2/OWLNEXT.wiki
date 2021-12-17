# Documentation explicative 
Pour la réalisation de ce test j'ai utilisé le langage C# c'est le langage orienté objet avec lequel j'ai le plus de facilité pour développer.
Pour ce qui du contenu du test : 
Pour la première partie du test qui était d'afficher les du taux actuel pour une paire de devise pour faire ceci j'ai du faire appel dans un premier temps à l'url "https://api.ibanfirst.com/PublicAPI/Cross" qui m'a permis de récupérer toutes les paires de devises existantes dans l'API. Pour faire suite à ça j'ai donc utilisé cette liste pour requêter chaque paire de devise grâce à l'url "https://api.ibanfirst.com/PublicAPI/Rate/ {paire de devise}" et les afficher.
Pour la deuxième partie qui avait pour but d'enregistrer périodiquement le taux change en fonction de la paire de change j'ai utilisé un "worker" afin que la méthode Save soit appelée toutes les 10 mins.
Et enfin la dernière partie j'ai créé une méthode capable de regarder le plus faible et le plus fort taux de change en deux devises lors de la journée en cours en requêtant la bdd (mon fichier .txt en Json) afin de récupérer toutes les valeurs et comparer.   

# Documentation de déploiement 
Afin que le déploiement en local se passe parfaitement il faut d'abord créer un fichier .txt et récupérer son lien (exemple:@"E:\Diiage\CSharpBDDJson.txt") afin que les données en json puissent s'écrire et servir de BDD ensuite remplacer ce lien dans la page "RatePairsRepository.cs" et modifier la valeur de la variable fileName.

### PS : L'API  IBAN First n'était plus requêtable en ce vendredi après-midi (env 17h15) je n'ai donc pas pu réaliser mes derniers tests