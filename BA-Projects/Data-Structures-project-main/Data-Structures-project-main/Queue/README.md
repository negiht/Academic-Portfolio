[Software projects](../../../) / Java

# Double-ended queues

Use one deque implementation for DNA palindrome checks and expression conversion.

## Source guide

- [Interface](src/ergasia/StringDoubleEndedQueue.java) and [implementation](src/ergasia/StringDoubleEndedQueueImpl.java) define operations at both ends of the queue.
- [DNA palindrome](src/ergasia/DNAPalindrome.java) applies the structure to sequence comparisons.
- [Postfix to infix](src/ergasia/PostfixToInfix.java) builds an expression from operands and operators.

## Compile from source

Run these commands from the Queue directory with a JDK. The last two commands start separate console exercises.

```sh
javac -d build src/ergasia/*.java
java -cp build ergasia.DNAPalindrome
java -cp build ergasia.PostfixToInfix
```
