# **Målpinde**

## 1. Eleven kan anvende et programmeringssprog til at udarbejde mindre konsolprogrammer, herunder fejlfinde og teste dem. (overordnet mål som punkt 1-12 dækker.)
  
## 2. Eleven kan vælge en hensigtsmæssig datatype til en opgave.
```csharp
using System;

namespace Datatyper
{
    class MainClass
    {
        public static void Main(string[] args)
        {
            //int = heltal, float = kommatal, double = kommatal, char = karakter (bogstaver)

            //float myFloat = 10.15; //du kan bruge float men double er the way to go
            int myInt = -150;
            double myDouble = -40.321;
            char myChar = 'a';

            Console.WriteLine(myInt);
            Console.WriteLine(myDouble);
            Console.WriteLine(myChar);
            Console.ReadKey();

           
        }
    }
}
```

## 3. Eleven kan oprette og gøre brug af både enkelt-og multidimensionelle arrays.

### introduktion til arrays
```csharp
using System;

namespace Arrays
{
    class MainClass
    {
        public static void Main(string[] args)
        {
            int[] numbers = {0, 2, 4, 6, 8, 10};
            numbers[5] = -25;
            Console.WriteLine(numbers[5]);
            //index 0 = 0, index 1 = 2, index 2 = 4, index 3 = 6, index 4 = 8, index 5 = 10
            //må ikke gå mindre eller højere end dine valgte arrays
        }
    }
}

// Arrays er en samling af værdier i samme kasse. Indeholder som regel int værdier
// Index er indgangen/døren til værdien
// starter ved 0 og forøges med en for hvert element i array'ed
```
### arrays - temperatur
```csharp
using System;

namespace ArraysTemperatur
{
    class MainClass
    {
        public static void Main(string[] args)
        {
            Double sum = 0;
            Temp t = new Temp(100, 52, 98, 30, 11, 54, 87);

        }
        public class Temp
        {
            private int[] temp = new int[7]; // array 
            public Temp(int d1, int d2, int d3, int d4, int d5, int d6, int d7)
            {

                temp[0] = d1;
                temp[1] = d2;
                temp[2] = d3;
                temp[3] = d4;
                temp[4] = d5;
                temp[5] = d6;
                temp[6] = d7;


                {
                    for (int c = 0; c < 7; c++) ;
                }

                Console.Write("Gennemsnittet er {0} ");

                {

                }

            }
        }
    }
}
```
- Et multidimensionalt array er et array med mere end én dimension. Bruges ofte i scenarier, der involverer tabel osv.
```csharp
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

# Accessing elements by row and column indices
print(matrix[1][2])  # Output: 6 (second row, third column)
```
- enkelt dimensional array indeholder elementer i en lineær sekvens. Tilgås ved hjælp af et enkelt indeks
- Indeholder elementer i en gitterlignende struktur med flere dimensioner. Tilgængelig ved hjælp af flere indekser (en for hver dimension).
## 4. Eleven kan erklære og anvende simple metoder.
```csharp
static int AddNumbers(int a, int b)
{
    int result = a + b;
    return result;  // Denne værdi returneres
}
```
## 5. Eleven kan diagrammere sit arbejde.
![image](https://github.com/Darhaq/WikiOpgave/assets/116630093/db5a2cdc-dc5b-4a85-b93f-9b19c310faff)

## 6. Eleven kan benytte forskellige kontrolstrukturer.

If/Else statement
```csharp
using System;

namespace Ifelsestatements
{
    class MainClass
    {
        public static void Main(string[] args)
        {
            int dice = 6;
            // 3+ for at ramme
            if (dice >= 3) {
                if (dice == 6)
                    Console.WriteLine("CRITICAL HIT!");
                else
                    Console.WriteLine("Hit!");

                Console.WriteLine("Monster takes damage");
            }
            else
                Console.WriteLine("Miss!");
        }
    }
}

//Udføre ikke else miss! eller noget andet statement siden if statement er true: 5 >= 3
//Hvis dice er mindre end 3 så går den ned til else miss! statement fordi if statement er false: 2 >= 3
//else if (dice == 6)
//Console.WriteLine("CRITICAL HIT! MONSTER LOST ITS HEAD!");
//Else if, når man gerne vil adde en anden if statement
```
### For og while loops
```csharp
using System;

namespace Loops
{
    class MainClass
    {
        public static void Main(string[] args)
        {
            //while loop:

            int i = 0;
            while (i <= 10) 
            Console.WriteLine(i);
            i++;
            //Kan skrives i en sætning hvis du ligger i++ i writeline parenteserne
            //post inscrement^^ Den tæller op til 10 fra 0
            //hvis du skriver det ++i så tæller den faktisk en mere op, så fra 0 til 11

            //do-while loop

            int i = 0;
            do {
            Console.WriteLine(i++);
            } while (i <= 10);


            //både while og for loop
            int k = 0; //initialiseringen er her
            while (k <= 10) { //boolske udtryk er her
                Console.WriteLine(k); 
                k++; //ændringen er her

            }

            for (int i = 10; i >= 0; i--)
                Console.WriteLine(i);

            //resultatet er at den tæller fra 0-10 2 gange. En gang for while loop, den anden for for loop
                

        }
    }
}
```
### Switch statements/cases
```csharp
using System;

namespace SWITCHCASE
{
    class MainClass
    {
        public static void Main(string[] args)
        {
            string tast;


            Console.WriteLine("Vælg drink ");

            tast = Console.ReadLine(); 

            switch (tast)

            {

                case "1":

                    Console.WriteLine("sex on the beach - 150$ ");

                    break;

                case "2":

                    Console.WriteLine("bloody mary - 300$ ");

                    break;

                case "3":

                    Console.WriteLine("vodka soda - 20$ ");

                    break;


                default:

                    Console.WriteLine("Du har ikke tastet 1,2 eller 3 tast return");

                    break;

            }

            Console.ReadKey();
        }
    }
}
```

## 7. Eleven kan erklære og bruge variable samt konstanter.
```csharp
using System;

class Program
{
    static void Main(string[] args)
    {
        // Deklarer variabler for længde og bredde
        double længde, bredde;
        
        // Tildel værdier til variablerne
        længde = 5.0;
        bredde = 3.0;

        // Beregn arealet af rektanglet
        double areal = længde * bredde;

        // Vis resultatet
        Console.WriteLine("Rectangle Areal: " + areal);

        // Angiv en konstant for konvertering
        const double KonverteringRate = 0.621371;

        // Konverter kilometer til miles
        double kilometer = 10.0;
        double miles = kilometer * KonverteringRate;

        // Vis den konverterede afstand
        Console.WriteLine("Distance i Miles: " + miles);
```

## 8. Eleven kan redegøre for brugen af kodekommentar.
- 1-linjes kodekommentar
- multi-linjers kodekommentar
```csharp
int alder = 25;  // Gemmer brugerens alder

/*
Denne kodeblok beregner den
nedsatte pris for et produkt.
Den tager højde for den oprindelige
pris og den gældende rabat.
*/
```

## 9. Eleven kan versionsstyre sit arbejde.
- viser jeg selv fysisk

## 10. Eleven kan benytte et debugging-værktøj.


## 11. Eleven kan vælge hensigtsmæssige datatyper til variable og metoder.

## 12. Eleven kan erklære og oprette metoder i et objekt med og uden returværdi og parametre, samt gøre brug af disse.