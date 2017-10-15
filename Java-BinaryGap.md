```java
public int solution(int number) {
   int longestSequence = 0;
   int count = -1;
   int rightBit = 0;

   while (number > 0) {
      // get right most bit & shift right
      rightBit = number & 1;
      number = number >> 1;

      if (0 == rightBit && count >= 0) {
         count++;
      }

      if (1 == rightBit) {
         longestSequence = count > longestSequence ? count : longestSequence;
	 count = 0;
      }
   }

   return longestSequence;
}
```