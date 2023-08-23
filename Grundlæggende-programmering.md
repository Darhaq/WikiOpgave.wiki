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

## 7. Eleven kan erklære og bruge variable samt konstanter.

## 8. Eleven kan redegøre for brugen af kodekommentar.

## 9. Eleven kan versionsstyre sit arbejde.

## 10. Eleven kan benytte et debugging-værktøj.

## 11. Eleven kan vælge hensigtsmæssige datatyper til variable og metoder.

## 12. Eleven kan erklære og oprette metoder i et objekt med og uden returværdi og parametre, samt gøre brug af disse.