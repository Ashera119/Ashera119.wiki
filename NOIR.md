int nde;

int moyenne;

string nom, prenom;

int agesE;

int i = 0;

int recherche;

Console.WriteLine("Bonjour veuillez indiquer le nombre l eleves");

nde = int.Parse(Console.ReadLine());

while(nde < 0   nde > 30)

{

    Console.WriteLine("impossible veuillez mettre un nolbre valide");


    nde = int.Parse(Console.ReadLine());

}

string[] tabnom = new string[nde];

string[] tabprenom = new string[nde];

float[] tabmoyenne = new float[nde];

int[] tabage = new int[nde];


for (i = 0 ; i < nde; i++)

{

    Console.WriteLine("entre le nom");


    nom = Console.ReadLine();

    tabnom[i] = nom; 

    Console.WriteLine("entrer le prenom");


    prenom = Console.ReadLine();

    tabprenom[i] = prenom;

    Console.WriteLine("quelle age a ce jeunne homme ?");


    agesE = int.Parse(Console.ReadLine());

    tabage[i] = agesE;


    while (tabage[i] < 0  tabage[i] > 19)

    {

        Console.WriteLine("Erreur le gamin dois avoir moins ou 18 ans pile poil negro");

        agesE = int.Parse (Console.ReadLine());

        tabage[i] = agesE;


    }



    Console.WriteLine("entre la putain de moyenne de eleve de merde");

    moyenne = int.Parse(Console.ReadLine());

    tabmoyenne[i] = moyenne;



}


Console.WriteLine("donnez moi le numéro de l'eleves que vous voulez voir il y en a "+nde+" au totals");


nde = int.Parse(Console.ReadLine());

nde = nde - 1;


Console.WriteLine("nom : "+tabnom[nde]);

Console.WriteLine("prenom : "+tabprenom[nde]);

Console.WriteLine("moyenne : "+tabmoyenne[nde]);

Console.WriteLine("age: " + tabage[nde]);

c bon ce code c'est une version amélioré de mon code
