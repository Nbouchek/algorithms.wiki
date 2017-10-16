## Main idea
* **Use binary xor**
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

`7`

<a href="http://tpcg.io/F1K178" target="_blank">Live Demo</a>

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

<a href="http://tpcg.io/8wyyGb" target="_blank">Live Demo</a>


## Complexity

   | Time                 | Space               | Score |
   | -------------------- |:-------------------:| -----:|
   | **O(n)**        | **O(1)**            | 100%  |