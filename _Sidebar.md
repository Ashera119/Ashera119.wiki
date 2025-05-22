using System;


class Program

{

    static void Main()

    {

        int eleve;

        int i;


        Console.WriteLine("Combien y a-t-il d'eleves");

        eleve = int.Parse(Console.ReadLine());


        while (eleve <= 0)

        {

            Console.WriteLine("Donne moi un nombre positif");

            eleve = int.Parse(Console.ReadLine());

        }


        string[] nom = new string[eleve];

        string[] prenom = new string[eleve];

        float[] moyenne = new float[eleve];

        int[] age = new int[eleve];


        for (i = 0; i < eleve; i++)

        {

            Console.WriteLine("Donne moi ton nom");

            nom[i] = Console.ReadLine();


            Console.WriteLine("Donne moi ton prenom");

            prenom[i] = Console.ReadLine();


            Console.WriteLine("Donne moi ton age");

            age[i] = int.Parse(Console.ReadLine());


            while (age[i] > 22  age[i] <= 0)

            {

                Console.WriteLine("Vous etes trop vieux ou age invalide. Vous devez avoir entre 1 et 22 ans");

                age[i] = int.Parse(Console.ReadLine());

            }


            Console.WriteLine("Donne moi ta moyenne");

            moyenne[i] = float.Parse(Console.ReadLine());


            while (moyenne[i] < 0)


            {

                Console.WriteLine("Donne moi un nombre positif");

                moyenne[i] = float.Parse(Console.ReadLine());

            }

        }


        for (int g = 0; g < eleve; g++)

        {

            Console.WriteLine("Voici le nom : " + nom[g]);

        }


        Console.WriteLine("Quel eleve veux-tu afficher ? (donne un numero entre 0 et " + (eleve - 1) + ")");

        int num = int.Parse(Console.ReadLine());


        while (num < 0  num >= eleve)

        {

            Console.WriteLine("Numero invalide. Donne un numero entre 0 et " + (eleve - 1));

            num = int.Parse(Console.ReadLine());

        }


        Console.WriteLine("Nom : " + nom[num]);

        Console.WriteLine("Prenom : " + prenom[num]);

        Console.WriteLine("Age : " + age[num]);

        Console.WriteLine("Moyenne : " + moyenne[num]);


        if (moyenne[num] < 50)

        {

            Console.WriteLine("Vous redoublez");

        }

        else


        {

            Console.WriteLine("Vous avez reussi votre annee");

        }

    }

}
