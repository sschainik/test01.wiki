//

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Task01
{
    class Program
    {
        static void Main(string[] args)
        {
            try
            {
                var array = Card.SortList(new Card[]
                {
                    new Card{ From="Мельбурн", To="Кельн"},
                    new Card{ From="Москва", To="Париж"},
                    new Card{ From="Кельн", To="Москва"},
                });
                foreach (var item in array)
                {
                    Console.WriteLine(item.From + " - " + item.To);
                }

            }
            catch (Exception ex)
            {
                Console.WriteLine(ex.ToString());
            }
            Console.ReadKey();
        }
    }
    class Card
    {
        public string From { get; set; }
        public string To { get; set; }
        /// <summary>
        /// функция сортировки
        /// </summary>
        /// <param name="array"></param>
        /// <returns></returns>
        public static Card[] SortList(Card[] array)
        {
            var ret = new Card[array.Length];
            var first = array.Where(f => !array.Any(t => f.From == t.To)).ToArray();
            if (first.Length != 1) throw new Exception("Нет начальной карточки");
            ret[0] = first[0];
            for(int ind = 1; ind < array.Length; ind++)
            {                
                var to = array.Where(t=>t.From == ret[ind-1].To).ToArray();
                if (to.Length != 1) throw new Exception("Не уникальный пункт отправления или не найдена карточка с нужны пунктом отправления");
                ret[ind] = to[0];
            }
            return ret;
        }
    }
}

