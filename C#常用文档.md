### 类构建

***
```txt
        public class Democlass
        {
            public Democlass(string root = "my demo")
            {
                rootname = root;
            }
            public bool show()
            {
                Console.WriteLine(rootname);
                return true;
            }
            public static bool canNotRead()
            {
                Console.WriteLine("static can not read");
                return true;
            }
            public class DemoclassTwo: Democlass
            {
            }

            public string rootname;
        }

```
