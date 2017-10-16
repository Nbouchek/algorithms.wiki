## Main idea

## Java
```java
class OddOccurrencesInArray {
   public int solution(int[] A) {
      int res = 0;
      for (int elem: A) { res ^= elem;}
	 return res;
      }
}

public class OddOccurrencesInArrayDemo {
   public static void main(String[] args) {
      System.out.println("*** 2- OddOccurrencesInArray ***");
      int A [] = {1,2,3,4,5,1,2,3,4};
      OddOccurrencesInArray oddOccurrencesInArray = new OddOccurrencesInArray();
      System.out.println(oddOccurrencesInArray.solution(A));
   }
}
```

`
N = 10100000100011101010;`<br/>`Longest binaryGap = 5`

<a href="http://tpcg.io/Iugpza" target="_blank">Here is a live Demo</a>

## Python

```python
def solution(N):
    count = 0
    longest = 0
    found_one = False
 
    i = N    
         
    while i:
        if i & 1 == 1:
            if (found_one == False):               # a one is found set the flag to true
                found_one = True
            else:                                  
                longest = max(longest, count)      # compare to the current max and reset when it is the case
            count = 0
        else:
            count += 1                             # zero is found, so oncrement the counter
        i >>= 1                                    # right-shift
    
    return longest

if __name__== "__main__":
    N = 657642
    print "N = " + "{0:b}".format(N) + "\nlongestGap = " + str(solution(N))
```
### Output
`
N = 10100000100011101010` <br/>
`longestGap = 5`

<a href="http://tpcg.io/QxK4V1" target="_blank">Here is a live Demo</a>

## Complexity

   | Time                 | Space               | Score |
   | -------------------- |:-------------------:| -----:|
   | **O(log(n))**        | **O(1)**            | 100%  |