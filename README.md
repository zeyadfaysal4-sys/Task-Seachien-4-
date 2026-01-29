using System.Linq.Expressions;

namespace search__Task_Seachien_4_
{
    internal class Program
    {
        static void Main(string[] args)
        {
            
            try
            {
                Console.Write("Enter Text : ");
                string text = Console.ReadLine().ToLower();
                if (!text.Contains('e') && !text.Contains('o') && !text.Contains('i') && !text.Contains('u') && !text.Contains('a'))
                {
                    throw new Exception("Text not contain any vowels.");

                }
                else
                {
                    Console.WriteLine("Text contains vowels.");
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine(ex.Message);
            }
            
            try 
            {
              
                List <int> num = new List<int>();
                for (int i = 0;i < 5; i++)
                {
                    Console.Write("Enter Number : ");
                    int n = Convert.ToInt32(Console.ReadLine());
                    num.Add(n);
                }
                if (num.Count() == num.Distinct().Count())
                {
                    throw new Exception("No Numbers Are Repeated...");
                }
                else
                {
                    Console.WriteLine("Text Contains Repeated Number...");
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine(ex.Message);
            }
            
        }
    }
}
