## Main idea
Use the rightmost bit
## Java
```java
class BinaryGap {
   public int solution(int number) {
      int longestSequence = 0;
      int count = -1;
      int righMostBit = 0;

      while (number > 0) {
         righMostBit = number & 1;                                   // get right most bit & 
         number = number >> 1;                                       // shift right

         if (righMostBit == 0 && count >= 0) {
            count++;
         }

         if (rightBit == 1) {
            if(count > longestSequence) { longestSequence = count;} // increment if count is greater than the longest
            count = 0;                                              // reset count
         }
      }

      return longestSequence;
   }
}

public class BinaryGapDemo {
   public static void main(String[] args) {
      BinaryGap binaryGap = new BinaryGap();
      Integer integer = 657642;
      System.out.println("N = " + Integer.toBinaryString(integer) + ";\n Longest binaryGap = " + binaryGap.solution(integer));
   }
}
```

`
N = 10100000100011101010;`<br/>`Longest binaryGap = 5`

<a href="http://tpcg.io/b8qURQ" target="_blank">Here is a live Demo</a>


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