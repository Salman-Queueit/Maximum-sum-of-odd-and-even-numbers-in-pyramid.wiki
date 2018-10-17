using System;

namespace ConsoleApp2
{
    /// <summary>
    /// Represents a pyramid from which a path with the maximum by changing between even and odd numbers
    /// Suppose that you are on an even number, the next number you choose must be odd, or if you are on an odd number the next number must be even. In other words, the final path would be Odd -> even -> odd -> even
    /// sum can be calculated.  For example, In the triangle below, the 
    /// maximum total from top to bottom is 24 (allowing moves only to adjacent 
    /// numbers on the row directly below). That is, 3 + 7 + 5 + 9 = 24.
    ///Sample Input:
    ///1
    ///8 9
    ///1 5 9
    ///4 5 2 3
    ///Output:
    ///Max sum: 16
    ///Path: 1, 8, 5, 2
    /// </summary>

    class Program
    {
        static void Main(string[] args)
        {
            //pyramid as an input constants directly inside the code
            string input = PyramidConstants.PYRAMID_INPUT;

            //Reprsents the rows in pyramid. It is hard coded here as the number of rows are known here
            int[,] listofNumbers = new int[15, 16];

            var charArray = input.Split('\n');

            for (int i = 0; i < charArray.Length; i++)
            {
                var oddSum = 0;
                var evenSum = 0;

                var numArr = charArray[i].Trim().Split(' ');

                for (int num = 0; num < numArr.Length; num++)
                {
                    int number = Convert.ToInt32(numArr[num]);

                    //Checking if number is even or add
                    if (IsNumberEven(number))
                        evenSum += number;
                    if (IsNumberOdd(number))
                        oddSum += number;

                    listofNumbers[i, num] = number;
                }
            }

            for (int i = 13; i >= 0; i--)
            {
                for (int j = 0; j < 15; j++)
                {
                    listofNumbers[i, j] = Math.Max(listofNumbers[i, j] + listofNumbers[i + 1, j], listofNumbers[i, j] + listofNumbers[i + 1, j + 1]);
                }
            }
            Console.WriteLine($"Maximum sum: {listofNumbers[0, 0]}");
        }

        public static bool IsNumberOdd(int oddValue)
        {
            return oddValue % 2 != 0;
        }

        public static bool IsNumberEven(int evenValue)
        {
            return evenValue % 2 == 0;
        }
    }

    public static class PyramidConstants
    {
        /// <summary>
        /// Note that, each node has only two children here (except the bottom row). As an example, you can
        /// walk from 215 to 124 or 192, and then from 124 to 269, since 442 is even just like its parent.From
        /// 124 you cannot go to 117 because it is not a direct child of 124.
        /// </summary>
        public const string PYRAMID_INPUT = @"215
                                            192 124
                                            117 269 442
                                            218 836 347 235
                                            320 805 522 417 345
                                            229 601 728 835 133 124
                                            248 202 277 433 207 263 257
                                            359 464 504 528 516 716 871 182
                                            461 441 426 656 863 560 380 171 923
                                            381 348 573 533 448 632 387 176 975 449
                                            223 711 445 645 245 543 931 532 937 541 444
                                            330 131 333 928 376 733 017 778 839 168 197 197
                                            131 171 522 137 217 224 291 413 528 520 227 229 928
                                            223 626 034 683 839 052 627 310 713 999 629 817 410 121
                                            924 622 911 233 325 139 721 218 253 223 107 233 230 124 233";
    }
}