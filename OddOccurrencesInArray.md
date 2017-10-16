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
def solution(A):
    res = 0 
    for elem in A:
        res ^=elem
    
    return res

if __name__== "__main__":
    A = [1, 7, 2, 2, 3, 3, 4, 5, 5, 4, 7]
    print  "A = " + str(A) + " " + "\nOddOcurence = " + str(solution(A))
```
### Output
`
A = [1, 7, 2, 2, 3, 3, 4, 5, 5, 4, 7] ` <br/>
`OddOcurence = 1`

<a href="http://tpcg.io/QxK4V1" target="_blank">Here is a live Demo</a>

## Complexity

   | Time                 | Space               | Score |
   | -------------------- |:-------------------:| -----:|
   | **O(log(n))**        | **O(1)**            | 100%  |